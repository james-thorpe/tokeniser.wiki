> The code on this page is from the `token` branch

## Tokens
Conceptually tokens are very simple. They are just a group of states with a defined name.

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
`Define` is nothing more than a `Seq` which is preceeded by the construction of a new `Token`

### Token Structure

```go
type Token struct {
    Id    int    // Id of token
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

## Ambiguity Resolution

Most languages have ambiguities.  Consider the following from the [Go Specification](https://go.dev/ref/spec#Statements)
```
Statement  = Declaration | LabeledStmt | SimpleStmt |
             GoStmt | ReturnStmt | BreakStmt | ContinueStmt | GotoStmt |
             FallthroughStmt | Block | IfStmt | SwitchStmt | SelectStmt | ForStmt |
             DeferStmt .

SimpleStmt = EmptyStmt | ExpressionStmt | SendStmt | IncDecStmt | Assignment | ShortVarDecl .
```
If we reduced this to just the `ShortVarDecl` and the `ForStmt` 