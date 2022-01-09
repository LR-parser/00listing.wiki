_abbreviated from [Learn You a gocc for Great Good](https://github.com/goccmack/gocc/blob/master/doc/gocc_user_guide.pdf)_

## Introduction

- gocc is a compiler kit which generates lexers, parsers and stand-alone DFAs from an EBNF file.

- gocc lexers are deterministic finite state automata (DFA), which recognise regular languages.

- gocc parsers are pushdown automata (PDA), which recognise LR-1 languages. LR-1 is the set of languages, which can be parsed deterministically. Some context free grammars (CFG) are outside LR-1, because they produce ambiguous derivations. gocc recognises ambiguous grammars and can automatically resolve LR-1 conflicts.

- gocc can also be used to generate stand-alone finite state automata for parsing simple regular languages. See for example: see the mail address example.

- gocc supports action expressions, embedded in the input grammar, for the specification of semantic actions. For simple applications action expressions can be used to implement a syntax directed translation directly within the grammar. See the example in section~\ref{sec:first example}. For more complex applications the action routines can be used to build an abstract syntax tree (AST), which is further processed by later stages of the application.

- gocc has been successfully used to develop a query language compiler; a configuration / control language for a distributed system; parsers for protocol messages specified in ABNF etc.

- gocc was designed to be easy to use and experience has shown that its users _require very little background knowledge of language and compiler theory_ to apply it to simple language applications, such as syntax directed translation. An appreciation of mathematical formalism is usually enough and this guide is intended to provide sufficient information for such users, provided they understand:
