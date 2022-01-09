_**abbreviated** from [Learn You a gocc for Great Good](https://github.com/goccmack/gocc/blob/master/doc/gocc_user_guide.pdf)_

## Introduction

- gocc is a compiler kit which generates lexers, parsers and stand-alone DFAs from an EBNF file.

- gocc lexers are deterministic finite state automata (DFA), which recognise regular languages.

- gocc parsers are pushdown automata (PDA), which recognise LR-1 languages. LR-1 is the set of languages, which can be parsed deterministically. Some context free grammars (CFG) are outside LR-1, because they produce ambiguous derivations. gocc recognises ambiguous grammars and can automatically resolve LR-1 conflicts.

- gocc can also be used to generate stand-alone finite state automata for parsing simple regular languages. See for example: see the mail address example.

- gocc supports action expressions, embedded in the input grammar, for the specification of semantic actions. For simple applications action expressions can be used to implement a syntax directed translation directly within the grammar. See the example section of the [first example](https://github.com/LR-parser/00listing/wiki/Doc:-Learn-gocc#first-example). For more complex applications the action routines can be used to build an abstract syntax tree (AST), which is further processed by later stages of the application.

- gocc has been successfully used to develop a query language compiler; a configuration / control language for a distributed system; parsers for protocol messages specified in ABNF etc.

gocc was designed to be easy to use and experience has shown that its users _require very little background knowledge of language and compiler theory_ to apply it to simple language applications, such as syntax directed translation. An appreciation of mathematical formalism is usually enough and this guide is intended to provide sufficient information for such users, provided they understand:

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

## Getting started

1. In your command line run: `go get github.com/goccmack/gocc/` (go get will git clone gocc into GOPATH/src/github.com/goccmack/gocc and run go install)
1. Test your installation by running `make test` from `$GOPATH/src/github.com/goccmack/gocc`.


## Create and use a parser with gocc

Here is the high-level design of a user application, which uses a parser generated with gocc.

- The user creates a target grammar conforming to the gocc BNF standard.

- gocc reads the target grammar and generates the components, i.e.: the lexer, parser, token and error packages.

- The user also creates a package called by the compiler to execute semantic actions for each recognised production of the target grammar. The methods of the semantic package provided by the user correspond to the method calls specified in the action expressions of the target grammar.

- The user application initialises a lexer object with the input text. Then it calls the `Parse(...)` method of the parser.

- Once created, the lexer and parser objects may be used repeatedly for successive inputs. For each input the lexer must be initialised with the next input text and the parser's `Parse(...)` method called with a reference to the lexer.

- The parser reads a stream of tokens (lexical elements) from the lexer (lexer) by repeatedly calling the lexer interface method, `lexer.Scan()`.

			type Scanner interface {
			    Scan() (tok *token.Token)
			}

		Each call to `lexer.Scan` returns a pointer to token.Token.

- The lexer reads a stream of input characters and recognizes the tokens specified in the target grammar. After reaching the end of input it returns the end of input token to every call to `lexer.Scan()`.

- Whenever the parser recognises the complete body of a production of the target grammar, it calls the function specified in the action expression associated with that production alternative. The parsed symbols of the recognised production are passed as parameters to the action expression. The result of the action expression is placed on the parser's stack as an attribute of the recognised language symbol.

- When the parser recognises the complete start production of the grammar it calls its associated action expression. The result of the action expression is returned to the user application as type `interface{}` together with a `nil` error value.

- If the parser encounters an error in the input it may perform automatic error recovery. If the error is recoverable the parser places all the parsed language symbols associated with the error (completed productions as well as tokens) in a symbol of type `*errors.Error` and places this symbol on the parser stack. The parser then discards input tokens until it encounters an input token which may validly follow the recovered production and parsing continues normally. When error recovery is specified the user application must handle the error symbols which it may receive as attributes in calls to action expressions, or which may be returned as a top-level result of the parse to the calling application.

- If the parser encounters an irrecoverable error it returns a non-`nil` error value together with an **indeterminate** parse result.

## First example

This example shows how action expressions in the BNF can be used to implement a syntax directed translation scheme without the need for further user provided packages, such as AST.

The source code of the following example can be found at

	$GOPATH/src/github.com/goccmack/gocc/example/calc

The grammar implements the simple desktop calculator described in Dragon Book. The generated code is both a parser and an interpreter for the calculator.

The following files are provided by the user:

		calc.bnf	calc_test.go

- `calc.bnf` contains the grammar for this example.

- `calc_test.go` will be used to execute the generated code. It represents the user application.


### Step 1: generate code

To generate code we run gocc from the directory containing `calc.bnf` with the following command:

		gocc calc.bnf

After running gocc we see that the directory structure now contains the following files:

			> ls -R
			LR1_sets.txt	calc_test.go	first.txt	lexer_sets.txt	token
			calc.bnf	errors		lexer		parser		util
			./errors:
			errors.go
			./lexer:
			acttab.go		lexer.go		transitiontable.go
			./parser:
			action.go		actiontable.go		gototable.go		parser.go		productionstable.go
			./token:
			token.go
			./util:
			litconv.go	rune.go

The generated files are:

- [LR1_sets.txt and first.txt]() Files containing information about the parser table generation process. They are useful for debugging the parser.

- [lexer_sets.txt]() File containing information about the lexer generation process. It us useful for debugging the lexer.

- [errors/errors.go]() Declares `type Error`, which is used during automatic recovery from errors in the input.

- [lexer/]() Contains the files generated for the lexer.

- [parser/]() Contains the files generated for the parser. The interpreter code is embedded within `parser/productionstable.go`.

- [token/token.go]() Contains the declaration of the tokens of the grammar.

- [util/litconv.go]() Contains functions to convert a token literal to a value, e.g.: `int64` or rune.

- [util/rune.go]() Contains func() RuneToString, which is used by debug code in the lexer.

![image](https://user-images.githubusercontent.com/422244/148690520-7b6ad67c-1456-48c9-ae5c-60bd370cd591.png)

## Skipped contents

.  
.  
.  
***Content skipped. Check the [Learn You a gocc for Great Good](https://github.com/goccmack/gocc/blob/master/doc/gocc_user_guide.pdf) pdf for the skipped details***
.  
.  
.  

## Example: Using an AST

The following example illustrates the use of user-provided action expressions to produce a simple abstract syntax tree (AST) for a list of simple statements.

The code for the example can be found at

	$GOPATH/src/github.com/goccmack/gocc/example/astx

The grammar is in `ast.bnf`:

		<<
		import "github.com/goccmack/gocc/example/astx/ast"
		import "github.com/goccmack/gocc/example/astx/token"
		>>
		StmtList :
		      Stmt             << ast.NewStmtList($0) >>
		    | StmtList Stmt    << ast.AppendStmt($0, $1) >>
		;
		Stmt :
		      id               << ast.NewStmt($T0) >>
		;

At the top of the grammar is a file header section containing an import statement for the user-provided package,

	github.com/goccmack/gocc/example/astx/ast

The production action expressions will use functions from the package, `ast`.

The start production, `StmtList` returns a tuple: `(ast.StmtList, error)`, as we can see from the code of functions `NewStmtList` and `AppendStmt` in `$GOPATH/src/github.com/goccmack/gocc/example/astx/ast.go`:

		package ast
		import(
		    "github.com/goccmack/gocc/example/astx/token"
		)
		type (
		    StmtList	[]Stmt
		    Stmt 	string
		)
		func NewStmtList(stmt interface{}) (StmtList, error) {
		    return StmtList{stmt.(Stmt)}, nil
		}
		func AppendStmt(stmtList, stmt interface{}) (StmtList, error) {
		    return append(stmtList.(StmtList), stmt.(Stmt)), nil
		}
		// stmtList is passed using $T0.
		func NewStmt(stmtList *token.Token) (Stmt, error) {
		    return Stmt(stmtList.Lit), nil
		}

Note the following:

- The attributes of the language symbols in the production are passed to the action expressions as parameters, referred to as `$0, \$1`, ...

- The type of the parameters passed to the action expressions is `interface{}` and must be type asserted by the called function to the expected type.

- The parser will return the result of a successful parse, a `StmtList`, to the calling application as type `interface{}`. The calling application must type assert the returned value to the expected type.

If we run

	go test -v .

from the directory

	$GOPATH/src/github.com/goccmack/gocc/example/astx/

we get the following output:

    > go test -v .
    === RUN   TestPass
    input: a b c d e f
    output: [a b c d e f]
    --- PASS: TestPass (0.00s)
    === RUN   TestFail
    input: a b ; d e f
    Parsing failed as expected: 
	Error in S3: INVALID(0,;), Pos(offset=4, line=1, column=5), 
	expected one of: $ id
    --- PASS: TestFail (0.00s)
    PASS
    ok      github.com/goccmack/gocc/example/astx   0.006s

## Skipped contents

.  
.  
.  
***Content skipped. Check the [Learn You a gocc for Great Good](https://github.com/goccmack/gocc/blob/master/doc/gocc_user_guide.pdf) pdf for the skipped details***
.  
.  
.  



