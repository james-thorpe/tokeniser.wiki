> The code on this page is from the `machine` branch

Consider the following grammar ...

```go
// (abc|def)(ef?g)+
Seq(Alt("abc", "abd"), OneOrMore("e", Optional('f'), 'g'))
```
... and the resulting state machine is:

![Basic Ops](images/basic-ops.svg)

> __Side Note__ The state machine image above was created by the `Graph` function in `tokeniser_test.go`. `Graph` 
> will output the  state machine produced by
> compiling a grammar in Graphviz 'dot' format.  You can cut and paste the Graphviz code into
> [Graphviz online](https://dreampuf.github.io/GraphvizOnline)
> to render the state machine.

## State Machine Components
A state machine consists of _states_ and _transitions_ between the states.  As the state machine executes, it moves from
state to state based on the input matching a transition rule. 

### States
States are represented by circles in the diagram above.  Codewise, `State` is a simple Go struct.

```go
// Matcher returns true to indicate that a transition is valid for the rune r
type Matcher func(r rune) bool

type State struct {
    id            int            // id of state (used to debug and graph state machine)
    description   string         // text description of matcher (used to debug and graph state machine)
    nextStates    []*State       // possible outbound state transitions
    match         Matcher        // if true the state machine can transition to this state
}

type States = []*State
```
`Matcher` is a predicate that determines whether the `State` is valid for an input rune.
It is called by the `Run` function to advance the state machine.

### Transitions

Transitions are the paths between the states, and are labelled in the state machine diagram with their transition
rule. 

As can be seen in the example above, transitions can be complex.
1. Transitions can loop backwards. State 9 to 7
1. States can have multiple inbound transitions. State 7 has 3 inbound transitions.
1. States can have multiple outbound transitions.  State 7 has 2 outbound transitions.
1. There can be multiple transitions for a given input. State 0 transitions to states 1 and 4 on an input of 'a' 

## The Compiler

Both states and transitions are created by compilers.  A compiler is any function which conforms to the
`Compiler` type:
```go
type Compiler func(meta *Metadata, prevTail States) States
```
Compilers are created by the grammar functions as anonymous closures.  A specialised `Compiler` is created for each 
grammatical element. The compilers create state machine _fragments_ that consist of states and transitions, and
compose these into progressively larger fragments until the entire state machine is fully constructed. 

Fragments have a conceptual 'head' and 'tail'.  The tail of fragment[n] will be connected to the head of 
fragment[n+1]. Compilers receive the tail of the previous fragment in the `prevTail` argument and return the tail
of the fragment the compiler created. In the state machine above, the `Alt` compiler
would have returned a slice containing states 2 and 3 which was then passed to the `OneOrMore` compiler 
as the `prevTail` parameter.

`meta` is used to generate the State id values use by `Graph` to render state machine graphs.  It is completely
unnecessary for the construction of the state machine, although that will change when we look at token extraction.

## Grammar Functions

Grammar functions are Go functions used to express the grammar that the Tokeniser will parse. Grammar functions
all return a `Compiler`, and most are variadic functions with `Compiler` inputs.
Grammar Functions implicitly declare an Abstract Syntax Tree.

For example, the grammar for a Go decimal integer can be expressed as:
```go
Alt('0', Seq(Range('1','9'), ZeroOrMore(Optional('_'), Range('0', '9'))))
```
which **is** the Abstract Syntax Tree.

![Go Integer AST](images/go-int-ast.svg)

`Alt` takes 2 parameters: `0` and `Seq`  
`Seq` takes 2 parameters: `Range(1-9)` and `ZeroOrMore`.  
`ZeroOrMore` takes 2 parameters: `Optional` and `Range(0-9)`  
`Optional` takes the single parameter `_`

There are two types of nodes in the AST example above.
 
The leaf (blue) nodes define a set of runes to be matched. Functions that are leaf nodes
will be referred to as **Matchers** because they all define function of `Matcher` type.  
A Matcher will compile to a single `State` in the state machine.

The internal (white) nodes implement operations on the grammar and will be referred to as **Operators**.  When compiling,
the Operators create transition paths between states.

> In Summary, when compiling:
> - **Matchers** create states.
> - **Operators** create transition paths between the states.

### Match

`Match` is the only Grammar Function which creates a `State`.  It produces the following state machine fragment:

![Match Fragment](images/match.svg)

```go
func Match(matcher Matcher, description string) Compiler {
    return func(meta *Metadata, prevTail States) States {
        state := &State{
            match:         matcher,
            nextStates:    States{},
            id:            len(meta.states),
            description:   description}
        states := States{state}
        // connect previous states to this state
        connect(prevTail, states)
        // update metadata
        meta.states = append(meta.states, state)
        return states
    }
}
``` 

`Match` takes a `Matcher` and a `description`.  The `Matcher` determines whether there is a valid transition 
to the `State` for a given input rune.  The `description` is an aid to debugging and is also used
when generating state machine graphs.

The `connect` function connects `prevTail` to `states`, which is the head of the newly constructed fragment.


#### Convenience Matchers

The tokeniser provides some standard Matchers for convenience. 

```go
// MatchRune matches an input rune
func MatchRune(rn rune) Compiler {
    return Match(func(r rune) bool { return r == rn }, string(rn))
}

// Any matches any rune (always returns true)
func Any() Compiler {
    return Match(func(r rune) bool { return true }, "∀")
}

// OneOf returns true if an input rune is found in a string
func OneOf(options string) Compiler {
    return Match(func(r rune) bool { return strings.ContainsRune(options, r) }, options)
}

// Range returns true if an input rune is between low and high inclusive
func Range(low, high rune) Compiler {
    return Match(func(r rune) bool { return r >= low && r <= high }, string(low)+"-"+string(high))
}
```

### Sequence Operator

The `Seq` operator returns a `Compiler` that creates a linked list of fragments.

| Grammar Function     | State Machine Fragment           |
|----------------------|----------------------------------|
| `Seq('a', 'b', 'c')` | ![Sequence](images/sequence.svg) |


The implementation of `Seq` is
```go
func Seq(compilers ...any) Compiler {
    return func(meta *Metadata, prevTail States) States {
        for _, compiler := range compilers {
            prevTail = ConvertToCompiler(compiler)(meta, prevTail) // tail = prevTail for each iteration
        }
        return prevTail
    }
}
```
The `Seq` compiler just iterates the `compilers`, calling each in turn. The tail returned by each compiler
becomes the `prevTail` input into the next compiler. This creates a left to right depth-first traversal of the abstract
syntax tree defined by the grammar. This can be seen in the id values associated with each state.

> `ConvertToCompiler` provides some [syntactic sugar](https://en.wikipedia.org/wiki/Syntactic_sugar).  It allows us to pass runes or strings to `Seq` instead of Compilers.  
> `ConvertToCompiler` will call `MatchRune` or `MatchString` as required to convert each input parameter to a 
> Compiler before use.
> 
> Thus, instead of having to write `Seq(MatchRune('a'), MatchRune('b'), MatchRune('c'))`  
> we can simply say `Seq('a', 'b', 'c')` or `Seq("abc")`


### Optional Operator

`Optional` operator returns a `Compiler` which creates an optional fragment. 
This is equivalent to the regex operator '`?`'.  If we take our `Seq` above and 
make 'b' optional we get the following:

| Grammar Function               | State Machine Fragment           |
|--------------------------------|----------------------------------|
| `Seq('a', Optional('b'), 'c')` | ![Optional](images/optional.svg)|


```go
func Optional(compilers ...any) Compiler {
    return func(meta *Metadata, prevTail States) States {
        tail := Seq(compilers...)(meta, prevTail)
        return append(prevTail, tail...) // add prevTail to tail to create bypass path
    }
}
```
In our example, The `Optional` compiler creates a transition path which bypasses state 2 by prepending
`prevTail` (which contains state 1) to the `tail` returned by state 2.  Thus, when state 3 is being constructed
it receives a `prevTail` parameter that contains states 1 and 2.  State 3 connects itself as a transition target 
to the `prevTail` states resulting in the fragment diagrammed above.

> We have some additional syntactic sugar here.  Technically, `Optional` only takes a single `Compiler` input.  
> By treating the input as an implicit sequence we can write `Optional("abc")`, which is more expressive than
> `Optional(Seq("abc"))`.  All the operators except `Alt` allow an implicit sequence.

### OneOrMore Operator

`OneOrMore` returns a `Compiler` that creates a fragment that optionally repeats. 
This is equivalent to the regex operator '`+`'

| Grammar Function                | State Machine Fragment              |
|---------------------------------|-------------------------------------|
| `Seq('a', OneOrMore('b'), 'c')` | ![Optional](images/one-or-more.svg) |

```go
func OneOrMore(compilers ...any) Compiler {
    return func(meta *Metadata, prevTail States) States {
        firstHeadIx := len(prevTail[0].transitions) // identify no. of pre-existing transitions
        tail := Seq(compilers...)(meta, prevTail)
        head := prevTail[0].transitions[firstHeadIx:] // get new transitions as the head of this fragment
        connect(tail, head)                     // loop back to the head
        return tail
    }
}
```
The `Compiler` creates a loop from tail back to head. The problem is that we don't keep track of the fragment heads.

However...
- Every `Compiler` is passed `prevTail`.
- `prevTail` will always contains at least one previous state.
- `prevTail` states may already contain transitions to other fragments
- Once the child compilers are run, every state in `prevTail` will (also) be connected to head of the new fragment.

So provided we can isolate pre-existing transitions in a `prevTail` state, anything new must be the head of the
fragment we are constructing.

### ZeroOrMore Operator

`ZeroOrMore` returns a `Compiler` that creates a fragment that can repeat zero or more times.  
This is equivalent to the regex operator '`*`'

| Grammar Function                 | State Machine Fragment               |
|----------------------------------|--------------------------------------|
| `Seq('a', ZeroOrMore('b'), 'c')` | ![Optional](images/zero-or-more.svg) |

```go
func ZeroOrMore(compilers ...any) Compiler {
    return Optional(OneOrMore(compilers...))
}
```

`ZeroOrMore` is just `Optional(OneOrMore)`.  Note use of functional composition.

### Alt Operator

`Alt` creates alternate fragments.  This is equivalent to the regex operator '`|`',


| Grammar Function           | State Machine Fragment      |
|----------------------------|-----------------------------|
| `Alt("abc", "def", "ghi")` | ![Optional](images/alt.svg) |


```go
func Alt(alternatives ...any) Compiler {
    return func(meta *Metadata, prevTail States) States {
        tail := States{}
        for _, alt := range alternatives {
            altTail := ConvertToCompiler(alt)(meta, prevTail)
            tail = append(tail, altTail...)
        }
        return tail
    }
}
```

## Compiling the State Machine

The state machine is created by calling the `Compile` function, passing in a `Compiler` returned by a Grammar Function.
`Compile` adds a `start` state and an `end` state.  These simplify running the state machine and the end-of-input 
processing.

```go
func Compile(compiler Compiler) (start *State, end *State, meta *Metadata) {
    meta = &Metadata{states: States{}}
    prevTail := Any()(meta, States{})  // initial empty prevTail
    tail := Seq(compiler, rune(-1))(meta, prevTail)
    return prevTail[0], tail[0], meta  // prevTail and tail are guaranteed to only have one state
}
```
The results of `Compile` are passed to `Run` to run the state machine or to `Graph` to diagram it.

[Next: Running the State Machine](Running-the-State-Machine) 