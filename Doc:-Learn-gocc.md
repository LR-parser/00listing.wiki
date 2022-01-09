_abbreviated from [Learn You a gocc for Great Good](https://github.com/goccmack/gocc/blob/master/doc/gocc_user_guide.pdf)_

## Introduction

- gocc is a compiler kit which generates lexers, parsers and stand-alone DFAs from an EBNF file.

- gocc lexers are deterministic finite state automata (DFA), which recognise regular languages.

- gocc parsers are pushdown automata (PDA), which recognise LR-1 languages. LR-1 is the set of languages, which can be parsed deterministically. Some context free grammars (CFG) are outside LR-1, because they produce ambiguous derivations. gocc recognises ambiguous grammars and can automatically resolve LR-1 conflicts.

- gocc can also be used to generate stand-alone finite state automata for parsing simple regular languages. See for example: see the mail address example.

- gocc supports action expressions, embedded in the input grammar, for the specification of semantic actions. For simple applications action expressions can be used to implement a syntax directed translation directly within the grammar. See the example in section~\ref{sec:first example}. For more complex applications the action routines can be used to build an abstract syntax tree (AST), which is further processed by later stages of the application.

- gocc has been successfully used to develop a query language compiler; a configuration / control language for a distributed system; parsers for protocol messages specified in ABNF etc.

- gocc was designed to be easy to use and experience has shown that its users _require very little background knowledge of language and compiler theory_ to apply it to simple language applications, such as syntax directed translation. An appreciation of mathematical formalism is usually enough and this guide is intended to provide sufficient information for such users, provided they understand:

- The go language;
- How to use context free grammars;
- How to separate lexical, syntactic and semantic analysis.

More complex applications, such as compiled languages and advanced protocol message parsing require more background, especially:

- The relationship between languages, grammars and automata;
- The relationship between regular and context free grammars;
- The equivalence of finite state automata with regular grammars; and of pushdown automata with context free grammars;
- The meaning and limits of top down/predictive parsing, bottom up parsing and deterministic parsing;
- The implications of language ambiguity as well as shift/reduce and reduce/reduce conflicts;
- The implications of grammars that generate languages outside the class of context free languages;
- Compiler design.

## Definition of terms

- **AST** Abstract syntax tree
- **CFG** Context Free Grammar 
- **DFA** Deterministic Finite State Automaton. gocc lexers are DFAs. 
- **PDA** Pushdown Automaton. gocc parsers are PDA's, and can recognise all deterministically parseable (LR-1) languages.

## Getting started}

1. In your command line run: `go get github.com/goccmack/gocc/` (go get will git clone gocc into GOPATH/src/github.com/goccmack/gocc and run go install)
1. Test your installation by running `make test` from `$GOPATH/src/github.com/goccmack/gocc`.


