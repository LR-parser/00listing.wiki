_collected from http://lampwww.epfl.ch/teaching/archive/compilation-ssc/2000/part4/parsing/parsing.html_

### Scanners and Parsers

* Most compilers in practice have both a scanner for the lexical syntax and a parser for the context-free syntax.
* better modularity
* separation of concerns
* Characters Scanner Tokens
* Tokens Parser Syntax-Tree

### Bottom-Up Parsing

* A bottom-up parser builds a derivation from the terminal symbols, working toward the start symbol.
* It consists of a _stack_ and an _input_ .
* Four actions:
  * _shift_ , which pushes the next token onto the stack
  * _reduce_ , removes Y1, ...,Yk, which are the right-hand side of some production X = Y1 ... Yk. From the top of the stack and replaces them by X.
  * _accept_ , ends the parser with success.
  * _error_ , ends the parser with an error message.
* Question: How does the parser know, which action to invoke.


### LR(0) Parsing

* Idea: Use a DFA applied to the _stack_ to decide whether to shift or to reduce.
* The states of the DFA are sets of LR(0) itemize.
* An LR(0) item is of the form \[X = A \_ B \], where X is a non-terminal and A,B are strings of terminals and non-terminals (possibly empty).
* An LR(0) item describes a possible situation during parsing, where
  * X=AB. is a production, which is currently possible.
  * A is on the stack.
  * B is in the input.
  * the \_ describes the border between stack and input.
* Example: \[ E = T \_ "+" E \]


* Principle:
  * _shift_ , in a state where \[X = A \_ b B\] if the next token is b.
  * _reduce_ , in a state \[X = A \_\]
* The resulting parser is called LR(0), since it parses left-to-right, describes a rightmost derivation. The 0 means, that the parser uses no lookahead on the input.

### LALR(1) Parsing

* Sometimes, in specific states not all terminals from follow(X) can really occur.
* Idea: Propagate state-specific follow symbols.
* Reduce only if the symbol is in the state specific follow symbols.
* The resulting parser is called LALR(1) for Look-Ahead-LR.
* The number of states is the same as in LR(0) and SLR.
* This is, what JavaCUP uses (also yacc, bison).
* If an LALR(1) parser generator gives a conflict, then for all practical purposes it cannot know, what to do in certain situations.

### LR(1) Parsing

* LR(1) parsing refines the notion of state. A state is now a set of LR(1) itemize, where each item is of the form \[X = A \_ B ; c\] and c is a terminal.
  * X=AB. is a production, which is currently possible.
  * A is on the stack.
  * B c is in the input.
  * the \_ describes the border between stack and input.
* The rest of the construction is similar to LR(0), except that we reduce in a state with item \[X = A \_ ; c\] only if the next input token is c.
* The result is called LR(1) parsing, because now we use one token lookahead to make our decision.
* LR(1) parsers are slightly more powerful than LALR(1) parsers.
* But, there are many more LR(1) states than LR(0) states. Often we have a _state explosion_

### Semantic Actions

* A parser usually does more than just recognize syntax.
* It could:
  * Evaluate code (simple interpreter)
  * Emit code (single pass compiler)
  * Build an internal data structure (multi pass compiler, interpreter)
* Generally, a parser performs _semantic actions_
* In a machine-generated bottom-up parser, they are added to the grammar submitted to the parser generator.
* In a recursive descent parser, semantic actions are embedded in the recognizer routines.

### Top-Down Parsing

* Regular languages are limited in that they cannot express nesting.
* Therefore, finite state machines cannot recognize context-free grammars.
* Let's try it anyway: A = ident A numlit | numlit. leads after simplification to the following parser:


### Summary Top-Down Parsing

* A context-free grammar can be converted directly into a program scheme for a recursive descent parser.
* A recursive-descent parser builds a derivation top down, from the start symbol towards the terminal symbols.
* Weakness: Must decide what to do based on first input token.
* This works only if the language is LL(1).

### A Hierarchy of Grammar Classes

* _LR_(_k_+1) \> _LR_(_k_) (Further lookahead helps)
* _LL_(_k_+1) \> _LL_(_k_) (Further lookahead helps)
* _LR_(_k_) \> _LL_(_k_) (LR is better than LL)
* _LR_(1) \> _LALR_(1) \> _SLR_ \> _LR_(0)

### Top-Down / Bottom-Up

**Top-Down**

**+**  easy to write by hand.

**+**  flexible embedding in compiler possible.

**-** harder to maintain.

**-** error recovery can be tricky.

**-** deep recursion can be inefficient.

**Bottom-Up**

**+** larger class of languages and grammar.

**-** needs tool to generate

**-** less flexible to embed in compiler

**-** depends on quality of tool

Mixtures are possible. Some commercial compilers use recursive descent, with operator precedence for expressions to get rid of deep recursion.

### Deriving a Parser from EBNF

To derive a parser from a context-free grammar written in EBNF style:

* Introduce one function void A() for each non-terminal A
* The task of A() is to recognize sub-sentences derived from A, or issue an error if no A was found.
* Translate all regular expressions on the right-hand-side of productions as before, but
  * every occurrence of a non-terminal B maps to B()
  * Recursion in the grammar translates naturally to recursion in the parser.
* This technique of writing parsers is called parsing by _recursive descent_ or _predictive parsing_ .


### From EBNF to BNF

> For building parsers (especially bottom-up) a BNF grammar is often better, than EBNF. But it's easy to convert an EBNF Grammar to BNF:
>
> * Convert every repetition `{ E }` to a fresh non-terminal `X` and add
>
>       X = ε | X E
>
> * Convert every option `[ E ]` to a fresh non-terminal `X` and add
>
>       X = ε | E
>
>   (We can convert `X = A [ E ] B` to `X = A E B | A B`)
>
> * Convert every group `( E )` to a fresh non-terminal `X` and add
>
>       X = E


### About this document ...

[**LaTeX**2HTML](http://www-dsed.llnl.gov/files/programs/unix/latex2html/manual/) translator Version 97.1 (release) (July 13th, 1997)

Copyright (c) 1993, 1994, 1995, 1996, 1997, [Nikos Drakos](http://cbl.leeds.ac.uk/nikos/personal.html), Computer Based Learning Unit, University of Leeds.

The command line arguments were:  
**latex2html** -dir /home/czenger/lecture/parsing /home/czenger/lecture/parsing.htex.

The translation was initiated by Christoph Zenger on 4/6/2000
