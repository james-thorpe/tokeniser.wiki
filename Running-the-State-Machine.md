> The code on this page is from the `machine` branch

## The `Run` function
The state machine is run by the `Run` function below.

```go
func Run(compiler Compiler, reader io.RuneReader) (err error) {
    start, end, _ := compile(compiler)
    running := make(States, 0, 8)    // states that are being matched against the current rune
    pending := make(States, 0, 8)    // states that will be matched against the next rune
    running = append(running, start) // set start state
    // run state machine
    pos := 0
    r, _, rerr := reader.ReadRune()
    for r != -1 {
        if rerr == io.EOF {
            r = rune(-1)
        }
        pos++
        // for each running state ...
        for _, state := range running {
            // transition to nextState if possible
            for _, nextState := range state.nextStates {
                // if nextState is at this position then it is already pending so we can skip it
                // otherwise if NextState matches input add to pending
                if nextState.pos != pos && nextState.match(r) {
                    nextState.pos = pos
                    // if nextState == end then we must also be at the end of the input (r == -1)
                    // so we are all done.
                    if nextState == end {
                        return nil
                    }
                    // add nextState to pending so it becomes a running state for the next rune
                    pending = append(pending, nextState)
                }
            }
        }
        // if r == -1 then we are at the end of the file but not the end of the grammar
        if r == -1 {
            return ErrUnexpectedEOI
        }
        // no valid pending states ... so exit with error
        if len(pending) == 0 {
            return ErrGrammarMismatch
        }
        // swap running and pending states and clear the pending state for next iteration
        running, pending = pending, running
        pending = pending[:0]
        r, _, rerr = reader.ReadRune() // get next rune
    }
    // otherwise return the reader error
    return rerr
}
```
The `Run`function is short and well commented, but in summary:
1. The state machine always starts at state 0 (the first `running` state); then
1. Reads an input rune.
1. Iterates the `nextStates` slice of each `running` state
1. If `match` returns true for `nextState` then `nextState` is added to the `pending` states.
1. When all the `nextStates` are tested, the `pending` states become the `running` states
1. Loop back and continue the process until we successfully reach the `end` state and return `nil`, 
or an error occurs and we return the `error`.

#### Example

Consider the grammar for the 
Go decimal integer and its associated state machine processing the input "1_234"

```go
Alt('0', Seq(Range('1', '9'), ZeroOrMore(Optional('_'), Range('0', '9'))))
```
![Go Integer Grammar](images/go-int.svg)

The following table steps through `Run` showing the `running` and `pending`
states after processing rune each rune `r`.  The pink states are the running `states` and the pink arrows 
are the valid transitions to the `pending` states

| `running` | `r` | `pending` |                                            |
|-----------|--------|---------|--------------------------------------------|
| 0         | '1'    | 2       | ![Go Integer Grammar](images/go-int-0.svg) |
| 2         | '_'    | 3       | ![Go Integer Grammar](images/go-int-1.svg) |
| 3         | '2'    | 4       | ![Go Integer Grammar](images/go-int-2.svg) |
| 4         | '3'    | 4       | ![Go Integer Grammar](images/go-int-3.svg) |
| 4         | '4'    | 4       | ![Go Integer Grammar](images/go-int-3.svg) |
| 4         | '-1'   | 5       | ![Go Integer Grammar](images/go-int-4.svg) |
| 5         | -      | -       | ![Go Integer Grammar](images/go-int-5.svg) |

## Concurrent Processing

The Go decimal (above) is a simple grammar because there is no ambiguity.  For each input rune r
there is only one valid state.

However, consider the following.

```go
Alt("aab", "aac")
```

![Go Integer Grammar](images/concurrent-alt.svg)

For the input 'aac' we have the following

| `running` | `r`  | `pending` |                                                    |
|-----------|------|-----------|----------------------------------------------------|
| 0         | 'a'  | 1, 4      | ![Go Integer Grammar](images/concurrent-alt-0.svg) |
| 1, 4      | 'a'  | 2, 5      | ![Go Integer Grammar](images/concurrent-alt-1.svg) |
| 2, 5      | 'c'  | 6         | ![Go Integer Grammar](images/concurrent-alt-2.svg) |
| 6         | '-1' | 7         | ![Go Integer Grammar](images/concurrent-alt-3.svg) |
| 7         | -    | -         | ![Go Integer Grammar](images/concurrent-alt-4.svg) |

It is not until we get to the 3rd character 'c' that we can tell which branch of the state machine is correct.
The `Run` function will process both branches concurrently.  `pending` and `running` will contain multiple states
until the ambiguity is resolved by an input that unique to a single state (or an error if there is no matching state).

The idea of processing all states concurrently was first published by Ken Thompson in 1968.  The beauty of this
approach is that the state machine executes in linear time proportional to the size of the input.  Each input rune `r`
will only ever be processed once.

## Resolving ambiguous grammars

Whenever we get an `Alt` grammar function where 2 branches of the state machine complete simultaneously we end up with
an ambiguous grammar.  Consider the following contrived example:
```go
Alt("abc", OneOrMore(Any()))
```

![Ambiguous Grammar](images/ambiguous-grammar.svg)

It is obvious that an input of `abc` will result in both branches transitioning to state 7 at the same time, resulting
in duplicate `pending` (and then `running`) states.  In order to prevent this we simply recognise that if a 
state is added to the `pending` slice it will be processed, and we do not need to add it again. For this reason `Run`
does the following check using `pos` as a flag before adding `nextState` to `pending`
```go
if nextState.pos != pos && nextState.match(r) {
	nextState.pos = pos
	...
}
``` 
The downside of putting runtime state (`pos`) into the `State` struct is that the state machine is no 
longer thread-safe.

[Next: Extracting Tokens](Extracting-Tokens) 