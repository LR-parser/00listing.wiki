## What parser generator are you using, if any?
https://www.reddit.com/r/ProgrammingLanguages/comments/bqfas1/survey_what_parser_generator_are_you_using_if_any/

Context: OSH uses hand-coded parsers in order to be compatible with all of bash's quirks [1].

I'm prototyping the brand new Oil language, and I feel like it will be a lot easier with a parser generator.

I'm inclined to reuse the Python infrastructure I've already worked with. I think it can be adapted.

However, I also noticed that Python is a huge outlier among programming languages!

It uses LL(1) parsing, while every other language that uses a parser generator uses yacc, or LALR(1) parsing.

http://python-history.blogspot.com/2018/05/the-origins-of-pgen.html

Examples:

- Ruby, R, and bash use yacc -- (sometimes with tons of ad hoc code in semantic actions)
- sqlite's Lemon (yacc clone)
- Rust (https://github.com/rust-lang/rust/blob/master/src/grammar/parser-lalr.y -- this surprised me, I thought it was going to be bootstrapped?)
- OCaml: uses ocamlyacc

(For completeness: Swift and Dart have hand-written parsers in C++, Go is hand-written in Go, Julia is hand-written in femtolisp, Lua is hand-written in C, etc.)

Other ways in which Python is an outlier:

- The grammar's syntax is EBNF with + and * rather than BNF [2]. I actually like this a lot! I find the yacc-style grammars with lots of recursion and empty alternatives hard to read. Does anyone else have an opinion on this?
- It doesn't use any semantic actions. It materializes a full parse tree and then immediately converts than to an AST. (which seems a bit wasteful, but I've never noticed it in practice, maybe because of .pyc files).

All things being equal, I would choose the parser generator that allowed EBNF. I am honestly not sure about the issue of expressiveness:

https://en.wikipedia.org/wiki/LALR_parser#LL_parsers

It seems like LL(1) can do everything I want? You just have to "refactor" the grammar a little. But you have to do that with yacc grammars too to avoid shift-reduce conflicts?

Python's grammar has one wart that I see due to ambiguity, for the arglist f(...). But I would probably have some of that with yacc too.

Anyway, I would like to see a link to your grammar if you are using one, and the tool that you use to process it!

I suspect many people are using hand-written parsers, but I do think there is an advantage to grammars for a brand new language.

[1] How to Parse Shell Like a Programming Language
[2] https://docs.python.org/3/reference/grammar.html

**dgryski**

Go's parser was originally in yacc but switched to a hand-written one for improved error messages.
https://www.reddit.com/r/golang/comments/46bd5h/ama_we_are_the_go_contributors_ask_us_anything/d03zx6f

**rsclient** 3 yr. ago

I took me a surprisingly short amount of time (a few weeks, 'hobby time') to convert my parser from a YACC-like tool to a hand-written parser. The #1 thing that made it workable is that I had a corpus of example programs with some amount of unit tests that were known to compile and tested "green". I just had to make sure they kept on compiling (and working)

**oilshell** OP

Bison/yacc generate a parser that uses global variables, at least by default. For example I think yychar or yytok or something is the current token, and it's a global.

That means you can't run two different parsers in two different threads at the same time -- it's not reentrant. This definitely matters for Lua, because a primary use case for Lua is running multiple interpreters in the same process, but in difference threads. They encapsulate everything in lua_State so you can do this.

(Bison might have evolved options not to generate code with globals; not sure.)


**IJzerbaard** 3 yr. ago

I've used both Coco/R and Bison (like yacc) a lot and some others like ANTLR and Gold a little (not enough to have really experienced them).

> It seems like LL(1) can do everything I want? You just have to "refactor" the grammar a little. But you have to do that with yacc grammars too to avoid shift-reduce conflicts?

In practice you can maybe get away with not refactoring that much. For example Coco/R and ANTLR offer a conflict resolution strategy that executes arbitrary user predicates, you can use these to do LL(k) parsing (even LL(*) parsing). With this, you can write your LocalVarDecl and ExpressionStatement without complaints that they both have Identifier in their START sets. And you can use them to disambiguate the old "< can be LT or signify the start of a Generic Parameter List"-problem.

Left recursion is often mentioned, but it's a means to an end (and ANTLR refactors direct left recursion), which leads to the next thing:

> The grammar's syntax is EBNF with + and * rather than BNF [2]. I actually like this a lot! I find the yacc-style grammars with lots of recursion and empty alternatives hard to read. Does anyone else have an opinion on this?

I like this about LL (PEG can do it too), instead of having to re-implement repetitions and optionals every single time they occur.

**oilshell** OP

Yeah I'm starting to think that the expressive argument is in-theory only. I would probably need to try the same grammar in an LL or LR parser to really be sure.

I guess what I feel like is that EBNF and BNF is an orthogonal issue and more important to the readability of the grammar than whatever contortions you have to do for LL vs. LR parsing algorithms.

. . . 

Oh well I will have to play with it some more. I guess the LL(1) parser is fairly expressive in the sense that it can handle a large range of languages, because you need semantic actions anyway to disambiguate things. But there are admittely some contortions. But when I go read all the LALR(1) grammars they look worse to me because of BNF...

The BNF forces you to make up a lot of names that don't really mean anything. Similar to what deep operator precedence does in CFGs.

**o11c** 3 yr. ago

An LL(1) language is powerful enough, but dictorsetmaker is a perfect example of why LL(1) grammars are awkward. Compare:

. . . 

Which LR(1) can do just fine, and it's an AST already with no need for semantic actions.

**oilshell** OP

Yeah, on second thought I agree. So that makes at least 2 warts due to LL parsing. Thanks for writing it out.
￼
I think that's relatively straightforward with the LL parser, or a PEG. It fits in naturally with recursive descent and pratt parsing.

Because every time you hit a token, you know what grammatical construct it belongs to. The parsers are "predictive".

In LR parsing, you push tokens onto a stack, and you only know what grammatical construct they belong to after that are popped off (as far as I understand -- I've never implemented LR parsing, or even used it very much.)

I do see the appeal of LR parsing, which is as you say -- that you have more information to make parsing decisions.

But that's also a downside for lexer modes.

I think that the backtracking or memoization of PEG can cause problems for lexer modes as well. The problem is that you don't want to look forward in one lexer mode, and then backtrack and do a different lexer mode. And ditto for memoization -- you don't want to memoize a token in the wrong mode. It might be OK in some cases but I think it's "wrong" if you look too far ahead.

Very nice! Good to see someone else using an LL parser generator :) I thought it was super weird that Python is the ONLY big/popular language I could find using a generated LL parser!!! (There was also Groovy using ANTLR, but they appear to be moving off of it (?))

Is there any connection between LL and EBNF? I know that ANTLR also does LL parsing, and it supports EBNF.

For some reason I've never seen a yacc-style generator that supports EBNF? e.g. yacc, bison, lemon, ocamlyacc ?

Hm answering my own question with some Googling: OCaml's Menhir is LR(1) and apparently supports EBNF.

http://gallium.inria.fr/~fpottier/menhir/

**RobertJacobson** 3 yr. ago

Knuth proved that **LR**(k) grammars can be parsed in linear time. In particular, he showed that LR(1) grammars can be parsed **_in linear time_**, and that for any LR(k) grammar there is an equivalent LR(1) grammar. (Which is slightly different, I suppose. In his paper he makes the claim of linear time.)

LL(1) grammars can aslo be parsed in linear time, but that isn’t true for LL(k) with k>1 in general. Any LL(k) grammar can be parsed in O(n4).

PEG can always be parsed in linear time.

**RobertJacobson** 3 yr. ago

Some other considerations:

- With an LR parser you can simultaneously construct inherited attributes, while LL parsers give you only synthesized attributes.
- There seems to be a debate about which of LL or LR is better for error messages, with some arguing that LR detects errors sooner than LL, while others don’t think it’s an advantage—and may be a disadvantage.
- Historically LR parsers have had larger memory requirements, but David Pager described how to construct a much smaller transition table in the late 70s, and incremental improvements have put LR and LL approximately on the same playing field.
- A generated LL parser is likely to be comprehensible.
- Claims that LL parsers are not as performant are anecdotal. I’m not sure this is still true. Even if it is, it may not matter for your application.
- Claims on the internet about worst case runtime complexity are sometimes very incorrect. Don’t take internet experts’ word for it. Also, the worst case tends to be unusual and depends on both the grammar and the input.
- Some people find the LL strategy’s grammar requirements too restrictive and feel that LL becomes unwieldy as the grammar complexity (language complexity) increases, leaving you trapped.
- I suspect LL parsers are popular because they are easy to write and understand. Major projects that use LL parsers do so primarily because they are not beholden to a tool, i.e. it gives them power to implement all manner of ad hoc magic. This is especially true for extremely complicated languages like C/C++, which is why GCC and clang both use a custom hand written parser based on recursive descent.
- Ira Baxter is a proponent of GLR parsers, which are far more forgiving with respect to ambiguity. PEG parsers are apparently the new hotness, and Pratt parsers are finally getting the credit they deserve, partly due to you! My point is, there are more than two choices these days.

**rain5** 3 yr. ago

after spending a good few months i'm kind of undecided on whether or not they're so great. What do you think about **PEG**s? In particular I think the guarantee of linear time execution from LALR type grammars is such a nice feature... but the cost of implementing them has a higher complexity.

**curtisf** 3 yr. ago

I wrote my own parser-generator, based on Peg (source here). Peg is nice because the only restriction on your grammar is that it can't be left-recursive.

In my experience with C/Java-esque grammars, left-recursion is generally only a problem for binary-operators, and only if you care about capturing operator precedence in the grammar, which I don't.

Hand-writing a grammar in C doesn't seem like a great use of my time. The currently generated code is more than 6000 lines, and while I'm sure a hand-written version would be much smaller, it's still much better to maintain a declarative 300 line grammar than a 2000 line C file.

I really did not enjoy using Flex and Yacc in school. It didn't do a whole lot for you; you still had to make an AST, manually annotate it with source locations, and manage allocation. Also, those are really large projects that you would have to install as a dependency in order to work on the compiler. Instead, I can write a ~1KLOC Lua script that does all of the work for me, and give me the freedom to add features as I need it, while only needing the dependency Lua (which is written in fairly portable C89 and available everywhere you can get a C compiler)

**incorrectwombat** 3 yr. ago

I'm using **ANTLR**. I'm not skilled at writing parsers, and using an existing parser generator lets me ignore this part of my compiler in the short term.

Eventually I'll probably switch to a hand-written parser, but I want to actually get things done.

**Feminintendo** 3 yr. ago

ANTLR4 is recursive descent but is the most flexible generator I know of in terms of accepting grammar specifications. It does the rewriting/refactoring for you and switches to precedence climbing on the fly for expression-like productions. It’s not the perfect solution for every job, but it demonstrates that LL/recursive descent doesn’t have to be restrictive.

**RobertJacobson** 3 yr. ago

I use ANTLR4 when I want to target multiple languages. Otherwise I usually write a recursive decent parser or Pratt parser by hand. Sometimes I'll use Bison.

**breck** 3 yr. ago

For the languages I work on, I use recursive descent implemented with a custom grammar language: http://treenotation.org/sandbox/grammars.html

In the past I've used ANTLR but in the long term I've found custom recursive descent to be the clearest, most flexible and easiest to maintain.


**conilense** 3 yr. ago

I've been using **Perl6**'s Grammars to create a scanerless parser. It works way better than I thought it would, lol. No need for third party tooling, I can actually create a stupid tree-walker interpreter on it. It is kind-of an LL parser I guess, and reminds me of PEGs. (edit: it is indeed a recursive descent, predictive parser).

Error handling in the Perl6 grammar sucks big time tho

I've also been implementing the same parser in JS with JSPeg library.

I tried haskell with Alex and Happy but kinda got bored by it, lol. Maybe someday I will come back to it

