> The code on this page is from the `token` branch

## Tokens
Conceptually, tokens are very simple. They are just a named `Seq` of states created with the `Define` function.

For example, take the grammar for a simplistic calculator:

```go
number := Define("number", OneOrMore(Range('0', '9')))
mul := Define("*", '*')
div := Define("/", '/')
add := Define("+", '+')
sub := Define("-", '-')
op := Alt(mul, div, add, sub)
calc := Seq(number, op, number)
```
The state machine generated from the grammar is

![Calculator](images/calc.svg)

> The blue boxes are the generated tokens.

It is important to understand that the "number" tokens are 2 different tokens with the same `Name`.  It is not
one "number" token used twice. The variable `number` contains a compiler to create a token, not the token
itself. The compiler is called twice in `calc` resulting in two tokens named "number".

Because tokens are unique and the tokeniser has a mechanism to deal with ambiguous grammars, the same token 
will never be entered concurrently.  The consequence is that it is possible to precreate the tokens at compile time, 
the `Run` method is then just responsible for tracking the position of the token in the input stream 
and capturing the `Value` of the token.

### Token Structure

```go
type Token struct {
    Id    int    // internal Id of token
    Name  string // Name of token
    Pos   int    // position of the start of token (in runes)
    Value []rune // the Value of token
}

type Tokens []*Token
```
`Token` is a simple structure.  The `Id` and `Name` are assigned in the `Define` function. `Pos` and `Value` are
runtime variables.

`Pos` is the start position of the token measured in runes (not bytes). It is not the offset in the input stream.
Multibyte UTF-8 encoded data will always have a different offset to `Pos`.

`Value` is the resulting token returned as a rune array.

### Token Definition
Tokens are created by the `Define` function which is implemented as follows:

```go
func Define(tokenName string, compilers ...any) Compiler {
    return func(meta *Metadata, token *Token, prevTail States) States {
        token = &Token{name: tokenName, id: len(meta.tokens)}
        meta.tokens = append(meta.tokens, token)
        tail := Seq(compilers...)(meta, token, prevTail)
        return tail
    }
}
```
`Define` is nothing more than a `Seq` which is preceded by the construction of a new `Token`

## Compiler and State

## Ambiguity Resolution

Most languages have ambiguities when tokenising.  Consider the following from the [Go Specification](https://go.dev/ref/spec#Statements)
```
Statement  = Declaration | LabeledStmt | SimpleStmt |
             GoStmt | ReturnStmt | BreakStmt | ContinueStmt | GotoStmt |
             FallthroughStmt | Block | IfStmt | SwitchStmt | SelectStmt | ForStmt |
             DeferStmt .

SimpleStmt = EmptyStmt | ExpressionStmt | SendStmt | IncDecStmt | Assignment | ShortVarDecl .
```
If we reduced this to just the `ShortVarDecl` and the `ForStmt` we have the following ambiguity.
```
    for := 6
    for _, value := range values {}
```

The tokeniser doesn't understand the context of a defined grammar - it does not understand reserved words, nor the fact
that the first option is a syntax error as a result.
It just knows that `for` is a valid token for both the `ShortVarDecl` and the `ForStmt` definitions.

So we have a couple of options:
1. Don't allow grammars like this.  Pass `for` and other reserved words back as generic identifiers and let the 
caller decide how to treat them.
2. Allow the grammar and pass both tokens back and let the caller work it out.
3. Introduce a precedence rule and return the token with the highest precedence.

The Tokeniser takes option 3.  The user can always implement option 1 regardless.

Ambiguous tokens can only occur as a result of an `Alt` function.  Precedence is determined by order of the parameters
passed to `Alt` on a left to right basis.

Consider the following (very truncated) grammar based on the above:

```go
shortVarDecl := Define("decl", OneOrMore(Range('a', 'z')))
forStmt := Define("for", "for")
statement := Alt(forStmt, shortVarDecl)
```
In this case, the "for" token has a higher precedence than the "decl" token so the "for" token and will be returned.