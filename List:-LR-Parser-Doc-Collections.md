
## Lists

- **How to write a compiler in Go: a quick guide**  
  https://www.freecodecamp.org/news/write-a-compiler-in-go-quick-guide-30d2f33ac6e0/  
  > The only outside package we need is gocc, which will help build the lexer and parser.  

  ==> https://github.com/LR-parser/go-compiler

- **How to implement case insensitive lexical parser in Golang using gocc?**  
  https://stackoverflow.com/questions/63477241/how-to-implement-case-insensitive-lexical-parser-in-golang-using-gocc
  > I need to build a lexical analyzer using Gocc, however no option to ignore case is mentioned in the documentation and I haven't been able to find anything related.

## Collections

### 一个s表达式求值器

_**abbreviated** from https://weakptr.site/p/a-s-exp-evaluator/_

==> https://github.com/LR-parser/minilang

2021年 12月 9日

用 gocc 生成 Parser/Lexer 。

## 词法定义

简单解释下 gocc 定义词法元素的 DSL 是怎么回事。gocc 的这个 DSL 是类似于 EBNF 的语法（自称）， `_letter: 'a'-'z'` 就是一条产生式，`:`前面是产生式的名称，后面是模式。

产生式名称也有特殊含义。

* `!` 开头的产生式会被 Lexer 忽略。
* `_` 开头的产生式叫做 `regDefId`，可以理解成给后面的模式定义的别名。
* `a-z`小写字母开头的是 `token`，也就是一般说的词法元素定义了。

值得注意的是 词法元素(`token`) 不能被用作其他词法元素产生式的模式部分，但 别名(`regDefId`) 可以，所以要注意要复用的规则应该定义成下划线开头。

比如说下面的例子。

    // example 1
    letter: 'a'-'z';
    identifier: letter; // Error!

    // example 2
    _letter: 'a'-'z';
    identifier: _letter; // OK

下面是求值器的词法元素定义。

    !whitespace: ' ' | '\t' | '\r' | '\n';
    !comment: ';' {.} '\n';

    //
    // identifier
    //
    _letter : 'a'-'z' | 'A'-'Z';
    _initial: _letter;
    _digit  : '0'-'9' ;
    _special_subsequent : '.' | '+' | '-' | '!' | '?';
    _subsequent: _initial | _digit | _special_subsequent;
    _peculiar_identifier: '+' | '-' | '.' '.' '.';
    _identifier : _initial { _subsequent } | _peculiar_identifier;
    identifier: _identifier;
    quoted_identifier: '#' _identifier;

    //
    // boolean
    //
    _boolean_t: '#' 't';
    _boolean_f: '#' 'f';
    boolean_t: _boolean_t;
    boolean_f: _boolean_f;

    //
    // string
    //
    _string_element: '\\' '"' | . | '\\' '\\';
    _string : '"' { _string_element } '"';
    string: _string;

    //
    // number
    //
    _sign: '+' | '-';
    _uint10: _digit { _digit };
    _ureal10 : ['.'] _uint10 | _uint10 '.' _digit {_digit};
    _number : [_sign] _ureal10;
    number: _number;

词法元素很简单，运算符也当成 identifier 处理了，万一要扩展也容易。

## 语法定义

gocc 的语法元素定义和词法元素定义差不多。产生式名称要用大写字母开头，后面跟的元素只能是 `token`、语法元素还有字符串字面量。另外就是在每个规则后面可以加上一个 "动作"，用过 flex/bison 的应该知道我说的啥。这个动作是一个表达式，求值后必须是 `interface{}, error` 这样的元组。这个求值结果会被 Parser 返回，所以需要在 Action 里就把 AST 组装好。

另外值得一提的就是语法元素的定义是不支持 `[]`、`{}` 这样的糖的，所以可选就得自己写成 `Opt: Value | empty` ，重复一或多次就得自己写成 `Elements: Element | Elements Element` 诸如此类。

    //
    // Syntax start here
    //

    <<
    import (
	"github.com/nnnewb/minilang/pkg/ast"
	"github.com/nnnewb/minilang/pkg/bnf/token"
    )
    >>

    //
    // value
    //
    Value
	: identifier            << ast.Identifier(string($0.(*token.Token).Lit)), nil >>
	| quoted_identifier     << ast.NewQuoted(ast.Identifier(string($0.(*token.Token).Lit[1:]))), nil >>
	| boolean_t             << ast.Boolean(true), nil >>
	| boolean_f             << ast.Boolean(false), nil >>
	| number                << ast.NewNumber(string($0.(*token.Token).Lit)) >>
	| string                << ast.String(string($0.(*token.Token).Lit)), nil >>
	| List                  << $0, nil >>
    ;

    //
    // list
    //
    ListElements
	: Value                 << ast.NewListWithInitial($0.(ast.Node)), nil >>
	| ListElements Value    << $0.(*ast.List).Append($1.(ast.Node)), nil >>
    ;
    List
	: "(" ListElements ")"  << $1, nil >>
	| "(" ")"               << ast.NewList(), nil >>
	| "#(" ListElements ")" << ast.NewQuoted($1.(ast.Node)), nil >>
	| "#(" ")"              << ast.NewQuoted(ast.NewList()), nil >>
    ;

s表达式本身就是一个括号括起来的列表，所以语法元素更简单了，直接把词法元素放进去就行。
