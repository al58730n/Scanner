# Scanner and Parser

A scanner and recursive descent parser for the Jay language, written in Java.

It works in two steps:

1. **Scanner**: reads the source file and breaks it into tokens.
2. **Parser**: reads the tokens, checks the grammar, and builds an abstract syntax tree.

## Files

| File | What it does |
|---|---|
| `TokenStream.java` | The scanner. `nextToken()` returns the next token. |
| `Token.java` | Holds a token's type and value. |
| `ConcreteSyntax.java` | The parser. `program()` parses a whole file and returns the tree. |
| `Program.java` | The tree's node classes (`Assignment`, `Loop`, `Binary`...) and how to print them. |
| `ScannerDemo.java` | Runs the scanner and prints every token. |
| `ParserDemo.java` | Runs the scanner and parser and prints the tree. |
| `prog1.jay` | Scanner test input. |
| `prog2.jay` | Parser test input. |

## How to run

```bash
javac *.java
java ScannerDemo
java ParserDemo
```

To scan a different file, change `file1` in `ScannerDemo.java`.
To parse a different file, change the path in `ParserDemo.java`.

# Scanner

## Token types

| Type | Examples |
|---|---|
| `Keyword` | `boolean` `else` `if` `int` `main` `void` `while` |
| `Identifier` | `a`, `counter`, `X3` |
| `Literal` | `0`, `44444`, `true`, `false` |
| `Separator` | `(` `)` `{` `}` `;` `,` |
| `Operator` | `+` `-` `*` `/` `=` `<` `>` `!` `<=` `>=` `==` `!=` `&&` `\|\|` |
| `Other` | Anything invalid, like `@`, `:`, or `3aaa2` |

## Rules

- Whitespace and `//` comments are skipped.
- Keywords are case sensitive. `while` is a keyword, `While` is an identifier.
- Two-character operators like `<=` and `!=` are read as one token.
- A single `&` or `|` is invalid. Only `&&` and `||` count.
- A number followed by a letter, like `3aaa2`, is invalid.

## Sample output

Input:

```
int i;
i = 7;
```

Output:

```
Token 1 - Type: Keyword - Value: int
Token 2 - Type: Identifier - Value: i
Token 3 - Type: Separator - Value: ;
Token 4 - Type: Identifier - Value: i
Token 5 - Type: Operator - Value: =
Token 6 - Type: Literal - Value: 7
Token 7 - Type: Separator - Value: ;
```

# Parser

## How it works

Each grammar rule has its own method in `ConcreteSyntax.java`. The parser looks at the current token to decide which method to call, and each method calls smaller methods for its parts.

`match(s)` checks that the current token is `s` and moves to the next one. If it isn't, the parser stops with a syntax error.

## Grammar

```
Program        → void main ( ) { Declarations Statements }
Declarations   → { Declaration }*
Declaration    → Type Identifier { , Identifier }* ;
Type           → int | boolean
Statements     → { Statement }*
Statement      → ; | Block | Assignment | IfStatement | WhileStatement
Block          → { Statements }
Assignment     → Identifier = Expression ;
IfStatement    → if ( Expression ) Statement [ else Statement ]
WhileStatement → while ( Expression ) Statement
Expression     → Conjunction { || Conjunction }*
Conjunction    → Relation { && Relation }*
Relation       → Addition { ( < | <= | > | >= | == | != ) Addition }*
Addition       → Term { ( + | - ) Term }*
Term           → Negation { ( * | / ) Negation }*
Negation       → [ ! ] Factor
Factor         → Identifier | Literal | ( Expression )
```

## Operator precedence

From loosest to tightest. Tighter operators run first.

| Level | Operators | Method |
|---|---|---|
| 1 | `\|\|` | `expression()` |
| 2 | `&&` | `conjunction()` |
| 3 | `<` `<=` `>` `>=` `==` `!=` | `relation()` |
| 4 | `+` `-` | `addition()` |
| 5 | `*` `/` | `term()` |
| 6 | `!` | `negation()` |

Parentheses override precedence. Operators on the same level group left to right, so `a - b - c` means `(a - b) - c`.

## Sample output

Input:

```
void main() {
    int x;
    x = 2 + 3 * 4;
}
```

Output:

```
Abstract syntax of the JAY Program: 
  Declarations: 
    Declarations = {<x, int>}
  Block: 
    Assignment: 
      Variable: x
      Binary: 
        Operator: +
        Value: 2
        Binary: 
          Operator: *
          Value: 3
          Value: 4
```

`3 * 4` sits deeper in the tree than `+`, so it runs first.

## Syntax errors

When the code breaks the grammar, the parser prints what it expected and what it found, then stops. For example, a missing `;`:

```
Syntax error - Expecting: ; But saw: Separator = }
```