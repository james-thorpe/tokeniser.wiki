## Overview

This project implements a programmable tokeniser in Go. It also contains a tutorial on the tokeniser's 
design and implementation. The tokeniser compiles and runs a state machine generated from
a grammar defined using Go functions. It is easily portable to other languages that support first-class 
functions and closures.   

For example, the grammar for a Go decimal integer taken directly from 
the [Go Specification](https://go.dev/ref/spec#decimal_digit) is:
```
decimal_digit     = "0" … "9"
decimal_digits    = decimal_digit { [ "_" ] decimal_digit }
decimal_lit       = "0" | ( "1" … "9" ) [ [ "_" ] decimal_digits ]
```
The equivalent grammar using Go functions is:
```go
decimal := Alt('0', Seq(Range('1', '9'), ZeroOrMore(Optional('_'), Range('0', '9'))))
```
Compiling the grammar results in a state machine as follows:

![Decimal State Machine](images/go-int.svg)

The state machine for a grammar can be run against an input string to validate that the input is grammatically correct.
With a little more work, we can extract tokens during the process.

> You can easily simulate running the state machine above.  The circles represent the states and the text 
> above each line indicates what the input rune needs to match to transition along that path to the next state. 
> Delta (δ) indicates a transition match for a subsequent rune, either the next part of the grammar 
> or the end-of-input marker.
>
> For example, the input string "1_234" will start at state 0 and transition through states 2, 3, 4, 4, 4, 5


## Assumed Knowledge

In an ideal tutorial, we would incrementally introduce the conceptual knowledge required along with the 
associated code. Building a programmable parser and using it to tokenise input 
requires several complex, interrelated concepts:
- Abstract Syntax Trees
- Regular Expression Parsing
- Non-deterministic Finite Automata
- Thompson's algorithm

This tutorial is concerned with implementation rather than theory. 
Thus, these concepts will be treated as assumed knowledge, which are covered in depth in textbooks and technical 
papers elsewhere.

> If you are unfamiliar with these concepts, or want to brush up on your theory, read 
> [Regular Expression Matching Can Be Simple And Fast](https://swtch.com/~rsc/regexp/regexp1.html) by Russ Cox.
> This is a fantastic paper discussing regular expression parsing, finite automata, and Thompson's
> algorithm.

## Implementation Notes

### Approach

The Tokeniser is written in a functional programming style and depends heavily on first-class functions
(functions as values) and closures.  This is because the problem domain has a very elegant functional solution 
rather than a preference for functional programming per se.  

The algorithm to compile the state machine and tokenise the input is of my own devising. 
I believe that it is novel, but given that 
plenty of smart people have worked on this problem for over 60 years, there is probably prior art somewhere. 
If anyone has come across my approach elsewhere please let me know. The concurrent-state execution of the 
state machine is credited to Ken Thompson in his 1968 paper _Regular Expression Search Algorithm_.

### Limitations

The tokeniser is not designed as a general-purpose regular expression parser, it is designed to support the
development of domain-specific languages (DSLs).  If you need regex, there is a very good regex implementation 
native to the Go language - so just use that.  Some things that the tokeniser does not support:
- partial matches
- back-references
- greedy vs non-greedy operations

All of these could be added, but within the scope of my requirements and for most DSL designs 
that I have worked with, they add a lot of complexity for little to no benefit.

### Project Structure

The entire Tokeniser is less than 250 lines of code including extensive commenting.  `tokeniser.go` contains the full source code, `tokeniser_test.go`
contains all the unit tests.

### Git Structure

The tutorial component of project has 2 main branches:
1. The branch `machine` contains the tutorial code to compile a grammar to a state machine and then execute the 
state machine to validate that an input is grammatically correct.
2. The branch `tokens` contains the tutorial code for token extraction.


[Next: Building the State Machine](Building-the-State-Machine) 