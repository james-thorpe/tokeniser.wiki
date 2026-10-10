> The code on this page is from the `token` branch

## Introduction to Tokens


What we have built up to now is a state machine that checks that an input matches a grammar.  It does this very
well. As long as some path through the state machine reaches the terminal state at the same time as the input
terminates, the pattern matches.  It does not matter how convoluted that path may be.

As soon as we introduce the concept of tokens, the path matters, and ambiguities arise that must be resolved.

### The path matters

Take the following two token definitions:

```go
1. Define("token", OneOrMore('a'))
2. OneOrMore(Define("token", 'a'))
```

Given an input of `aaa`, The first produces a single token with a value of `aaa`. The second produces 3 tokens
with a value of `a`.  The state machine is identical for both, but the looping path from state 1 to state 1 
produces a different outcome.

| `Define(OneOrMore)`            | `OneOrMore(Define)`            |
|--------------------------------|--------------------------------|
| ![](images/loop-in-define.svg) | ![](images/define-in-loop.svg) |

> **The graph() function** in tokeniser_test.go has been updated to produce the images above.
> 1. Tokens are delimited by a blue box, containing the name of the token and the token states.
> 2. Transitions between states that are internal to a token are in blue
> 3. Transitions which enter or exit a token are in red.

### Ambiguities

Most language grammars have ambiguities from the perspective of a tokeniser.
Consider the following from the [Go Specification](https://go.dev/ref/spec#Statements)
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

### Precedence Rules

To resolve ambiguities, we introduce two precedence rules:
1. First token wins
2. First completion wins

#### First token wins

Ambiguous tokens _normally_ occur as a result of an `Alt` function as seen above. Precedence is determined by 
order of the parameters passed to `Alt` on a left to right basis.  In other words, the first parameter is 
processed first.

Consider the following (very truncated) grammar based on the above:

```go
shortVarDecl := Define("decl", OneOrMore(Range('a', 'z')))
forStmt := Define("for", "for")
statement := Alt(forStmt, shortVarDecl)
```
In this case, the "for" token has a higher precedence than the "decl" token so the "for" token and will be returned.
First token wins.

#### First completion wins

It is possible to write pathologically bad grammars (don't do this!)
```go
Seq(Define("a1", OneOrMore('a')), Define("a2", OneOrMore('a')))
```

An input `aaa` will produce the following tokens: `{a1: a}, {a2: aa}`.  There is a valid transition path from the first 
to second token after the first 'a', so the first token is considered complete at that point.  First completion wins.
The remaining 'a's are consumed by the second token.  

This means that some grammars will fail that would otherwise succeed. For example.

```go
Seq(Define("a1", OneOrMore('a')), Define("a2", OneOrMore('ab')))
```
An input of `aaab` will fail because token a1 will match the first `a` only and the remaining input `aab` 
does not match `ab` required by token a2.  This type of error only occurs if the tail of a token contains 
the same characters as the head of a following token.

It is possible to try all combinations to see if one succeeds, but the added code complexity is just not 
worth the effort. In practice grammars have separators between tokens, this could be whitespace or some 
punctuation such as a comma.  This eliminates bad grammars like the one above.

### Tokens

Conceptually, tokens are simple. They are just a named state machine fragment created with the `Define` function.

For example, take the grammar for a simplistic calculator which supports integer numbers and 
the `*/+-` operators.

```go
number := Define("number", OneOrMore(Range('0', '9')))
mul := Define("mul", '*')
div := Define("div", '/')
add := Define("add", '+')
sub := Define("sub", '-')
op := Alt(mul, div, add, sub)
calc := Seq(number, op, number)
```
The state machine generated from the grammar is

![Calculator](images/calc.svg)

An input of `12*345` will generate 3 tokens: `{number: 12}, {mul: *}, {number: 345}}`

It is important to understand that the "number" tokens are two different tokens with the same `Name`.  It is not
one "number" token used twice. The variable `number` contains a compiler to create a token, not the token
itself. The compiler is called twice in `calc` resulting in two tokens named "number".

Because tokens are unique **and** the tokeniser has a mechanism to deal with ambiguous grammars, the same token 
will never be entered concurrently.  The consequence is that it is possible to precreate the tokens at compile time, 
which is a nice optimisation.  The `Run` method is responsible for tracking the position of the 
token in the input stream and capturing the `Value` of the token.

## Tokeniser changes

### Token

`Token` is both the definition and the runtime state of a token. This is a convenience and a memory optimisation based
on the fact that tokens are unique and not reentrant.

```go
type Tokens []*Token

type Token struct {
    Id    int    // Id of token
    Name  string // Name of token
    Pos   int    // position of the start of token (in runes, 0-based)
    Value []rune // the Value of token
}
```

The `Id` and `Name` are assigned in the `Define` function. `Pos` and `Value` are
runtime variables.  

`Pos` is the start position of the token measured in runes (not bytes). It is not the offset in the input stream unless
the input consists of single byte UTF-8 characters.  Multibyte UTF-8 encoded data will always have a 
different offset to `Pos`.

`Value` is the resulting token returned as a rune array.


### Compiler

To thread the token through the state machine, we modify the `Compiler` to take an additional token parameter.

```go
type Compiler func(meta *Metadata, token *Token, prevTail States) States
```

### Define

Tokens are created by the `Define` function.  Define is an operator that creates a token and then associates 
it with all the states within the scope of the definition.

```go
// Define associates a token with all states within the scope of the definition
func Define(tokenName string, compilers ...any) Compiler {
    return func(meta *Metadata, token *Token, prevTail States) States {
        token = &Token{Name: tokenName, Id: len(meta.tokens)}
        meta.tokens = append(meta.tokens, token)
        tail := Seq(compilers...)(meta, token, prevTail)
        return tail
    }
}
```

### State
Every `State` now has an associated token.  

```go
type States []*State
type State struct {
    id          int     // id of state (used to debug and graph state machine)
    description string  // text description of matcher (used to debug and graph state machine)
    nextStates  States  // possible next states depending on input
    match       Matcher // if true this state matches the input
    pos         int     // track pos of state in input stream to eliminate duplicate running states
    token       *Token  // token this state belongs to
    internal    bool    // indicates an internal path from another state in the same token
}
```
`internal` is use to keep track of internal vs external state transitions without having to add additional states to 
the state machine.
```go
Define("token", OneOrMore('a'))   // internal = true: the loop created by OneOrMore is inside the definition.
OneOrMore(Define("token", 'a'))   // internal = false: the loop created by OneOrMore is outside the definition.
```

### Match

`Match` is updated as follows:
```go
func Match(matcher Matcher, description string) Compiler {
    return func(meta *Metadata, token *Token, prevTail States) States {
        state := &State{
            id:          len(meta.states),
            description: description,
            nextStates:  States{},
            match:       matcher,
            pos:         -1,
            token:       token,
            internal:    false, 
        }
        connect(prevTail, States{state}, token)
        meta.states = append(meta.states, state)
        return States{state}
    }
}
```
`internal` is set to false.


### connect

`Match()` and `OneOrMore()` call `connect()` to create transitions between states.

```go
// connect each source state to each destination state by creating transitions from source
// to destination states.  Ensure:
// 1. There are no duplicate transitions
// 2. Internal loops take precedence over extrinsic ones
// Internal transitions are identified by source.token == dest.token == token
func connect(sourceStates States, destStates States, token *Token) {
    for _, source := range sourceStates {
        for _, dest := range destStates {
            if !slices.Contains(source.nextStates, dest) {
                source.nextStates = append(source.nextStates, dest)
            }
            // flag internal transition
            if source.token == dest.token && source.token == token {
                dest.internal = true
            }
        }
    }
}
```
`connect()` also handles the identification of internal nodes.  The `token` parameter is passed in by the enclosing
scope, so if it is not equal to the `source` (or `dest`) this cannot be an internal transition. Similarly,
unless `source == dest` this is not an internal transition.

### Compile

```go
// Compile the state machine given the initial compiler
func Compile(compiler Compiler) (start *State, end *State, meta *Metadata) {
    // create default token with fixed Id(0).
    token := &Token{Id: 0, Name: ""}
    meta = &Metadata{states: States{}, tokens: Tokens{token}}
    // append a start and end state to the grammar.  This simplifies end-of-input processing
    tail := Seq(Any(), compiler, rune(-1))(meta, token, States{})
    return meta.states[0], tail[0], meta //
}
```
`Compile` creates a default token with Id == 0.  All states which are not in a subsequently defined token will be 
assigned the default token.  The tokeniser will never return the default token, which makes it ideal for
ignoring whitespace.

## The `Run` Function

`Run` processes the state machine the same way as previously, except we terminate processing transitions once a token
completion is found to enforce the precedence rules.  First token wins & First completion wins.

```go
// Run tokenises input using the grammar described by compiler.
func Run(compiler Compiler, input []rune) (tokens Tokens, err error) {
    start, end, _ := Compile(compiler)
    input = append(input, -1)     // simplification for tutorial - don't do this in production
    running := make(States, 0, 8) // states that are being matched against the current rune
    pending := make(States, 0, 8) // states that will be matched against the next rune
    tokens = make(Tokens, 0, 8)
    running = append(running, start) // set start state
   
    for pos, r := range input {
        for _, state := range running { // for each running state .
            for _, nextState := range state.nextStates {
                if nextState.pos != pos && nextState.match(r) {
                    nextState.pos = pos
                    // if token changes between state, or we are looping backward on an extrinsic transition
                    // then we have finished a token and started a new one
                    if state.token != nextState.token || !nextState.internal {
                        // add previous token to tokens if not the "default" token
                        if state.token.Id != 0 {
                            state.token.Value = input[state.token.Pos:pos]
                            tokens = append(tokens, copyToken(state.token)) // copy token so we can reuse it
                            // if we have just processed the final state then return the tokens.
                            if nextState == end {
                                return tokens, nil
                            }
                            nextState.token.Pos = pos
                            // make nextState the only pending state to enforce token precedence 
                            // don't bother processing further states
                            pending = append(pending[:0], nextState)
                            goto processPending
                        }
                        // single character loops have state == nextState, so we cannot update nextState.token.pos
                        // until end of token processing is complete
                        nextState.token.Pos = pos
                    }
                    // if nextState == end then we must also be at the end of the input (r == -1)
                    // so we are all done.
                    if nextState == end {
                        return tokens, nil
                    }
                    pending = append(pending, nextState)
                }
            }
        }
        // if r == -1 then we are at the end of the file but not the end of the grammar
        if r == -1 {
            return nil, ErrUnexpectedEOI
        }
        // no valid pending states ... so exit with error
        if len(pending) == 0 {
            return tokens, ErrGrammarMismatch
        }
        // swap running and pending states and clear the pending state for next iteration
    processPending:
        running, pending = pending, running
        pending = pending[:0]
    }
    return nil, nil
}
```



