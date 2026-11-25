# Hunting bugs in Pharo with PerfUMate

A few weeks ago I presented Ume, Mate, and Shin, and I wondered: "What if I combine them and look for potential bugs in Pharo?"

This idea led to PerfUMate.

## PerfUMate

Each tool does one thing well:

- **Ume** is the fuzzer engine. It keeps mutating inputs and keeps the ones that look promising:
    - Coverage
    - Execution time
    - Method calls
- **Mate** generates object instances built from a grammar.
- **Shin** shrinks the potential bugs found until only the part that matters is left.

Wiring the three together in PerfUMate hides all of that behind some simpler abstractions.
So, given a few object inputs, the code to run, and what you're looking for:

```smalltalk
report := PerfUMate new
    examples: { order1. order2. order3 };
    benchmark: [ :order | Checkout new process: order ];
    lookFor: #slowInputs;
    budget: 5 minutes;
    run.

report open.
```

In short,
 - Mate learns the object grammar from the set of examples
 - Ume searches for inputs that are slow (or that break something, with `lookFor: #errors`)
 - and Shin shrinks every finding

The report provides the minimized found inputs, a few charts of the search, and Unit tests you can paste into your project so
the bug never comes back.

It's built mainly for performance bugs, but any property you can check works.

## The pipeline

![PerfUMate pipeline](images/flow.svg)

[The pipeline image from the README; use its full GitHub URL if the article lives elsewhere.]

When you call `run`, PerfUMate goes through five steps. The budget is split between them, so it
always finishes on time.

**1. Learn what an input looks like (Mate).** Mate infers a grammar from your examples: which
classes appear, what goes in each instance variable, how big the collections get, which ranges the
numbers live in. Three examples are a thin basis, so PerfUMate widens the grammar a bit: numbers get
a range ten times wider, collections can grow up to four times bigger. You can print the grammar,
edit it, and pass it back if you want to be stricter.

**2. Measure what "normal" is.** It runs your examples and a few freshly generated inputs, and keeps
the median time. That's the yardstick: when looking for slow inputs, "slow" means *five times slower
than this median* by default (`slowdown:`).

**3. Search (Ume).** This is where most of the budget goes. Ume starts from your examples and keeps
mutating them. There are six mutators, from the polite to the rude:

- generate a brand new input from the grammar;
- change one part of an input through its grammar (three flavours: the part that paid off least so
  far, a random part, or one that breaks exactly one rule of the grammar);
- repeat a few elements of a collection many times, which is how you build the "same thing, a
  thousand times" inputs that make code go quadratic;
- poke a single string or number: cut it, double it, put `0`, `-1` or `SmallInteger maxVal` in it.

Which mutator to use next isn't random: MOpt, a scheduler from the fuzzing literature, learns which
mutators pay off for *this* code and picks them more often. And each run is scored by what you asked
for: execution time (or method calls) for `#slowInputs`; new coverage and new errors for `#errors`.
The inputs with the best scores go back into the pool to be mutated again.

**4. Confirm.** A fuzzer's records are noisy, so every candidate is run again on its own. A slow input
is re-timed several times and has to stay above the limit; an error has to happen again, with the
same error class at the same place. Two inputs that fail the same way are one finding, not two.

**5. Shrink (Shin).** Each confirmed finding is minimized while it keeps failing the same way: Shin's
delta debugging over every collection and every string, numbers pushed towards `0`, `1` or `-1`.
If the original input respected the grammar, the small one does too, so you don't end up with a
"bug" that only exists in an impossible object. And if a shrunk slow input stops being slow when
measured again, you get the original instead.

What comes out is a `PerfUMateReport`: each finding with its original and minimized input, charts of
the search, the full trace of runs, and an SUnit test per finding that fails today and passes once
the bug is fixed. `report saveTo: 'out'` writes all of it as files (HTML, PNG charts, tests, a CSV
trace), and `PerfUMateReport fromFolder:name:` loads it back later.

## Pharo hunting EP 1

The idea for PerfUMate came from hunting bugs ( performance bottlenecks, unexpected behavior, or crashes ).
In this hunt, I explored the compiler, Pharo collections, STON, Zinc, and the JIT.
The result? Two sessions and a list of **31 potential bugs**.

[The hunt ran with Ume, Mate and Shin wired by hand, before PerfUMate existed. The campaigns below
are written the way they look in PerfUMate today.]

### What a campaign looks like

Before any fuzzing, I had to answer one question per library: *what should always be true?* That's
the whole trick. A fuzzer is great at finding inputs, but it only knows something is wrong if you
tell it what "right" means. Here's the NeoJSON campaign:

```smalltalk
MyHuntCampaigns class >> neojson [
    <perfumate>
    ^ PerfUMate new
        examples: #( '{"a":[1,2.5e10,-3,{"b":null,"c":true}]}' '[]' '"\u0000\t"' );
        benchmark: [ :json | MyHuntCampaigns checkNeoJSON: json ];
        lookFor: #errors;
        instrument: { 'Neo-JSON-Core' }
]

MyHuntCampaigns class >> checkNeoJSON: aString [
    | value |
    value := [ NeoJSONReader fromString: aString ]
        on: NeoJSONParseError do: [ :error | ^ self ].    "rejecting garbage is fine"
    (NeoJSONReader fromString: (NeoJSONWriter toString: value)) = value
        ifFalse: [ PerfUMateBrokenInvariant signal: 'round trip changes the value' ]
]
```

The rule hidden in the check: if NeoJSON rejects garbage with its own `NeoJSONParseError`, it's doing
its job. But a `MessageNotUnderstood`, a `SubscriptOutOfBounds` or a `ZeroDivide` is never a valid
answer to bad input, and neither is a value that changes on the way back. Those are findings.

The other campaigns follow the same pattern with a different property:

| Campaigns | Inputs | The property, roughly |
| --- | --- | --- |
| NeoJSON, NeoCSV, STON, Fuel | text | what you write, you read back equal |
| Compiler, number parsing, regex, Microdown | text | anything goes in, nothing but a syntax error comes out |
| Zinc: URLs, MIME types, encoders | text, bytes | parse, print, parse again: same thing |
| Fuel, STON | object graphs | a graph comes back with the same meaning, and its Sets still find their elements |
| Copying | object graphs | `deepCopy` and `veryDeepCopy` keep the meaning |
| Equality | object graphs | `=` is symmetric, and equal objects have equal hashes |
| Printing | object graphs | everything prints, and its `storeString` compiles back to an equal object |

The object graph campaigns came in a second round. In the first one, Fuel and STON found nothing:
Mate had only one small class to learn from, so it kept generating the same boring shapes. For the
second, the examples were graphs mixing every collection kind, Associations, Points, Intervals,
symbols, byte arrays, NaN and signed zeros, like this one:

```smalltalk
PerfUMateGraphBox
    first: (Set withAll: { Set withAll: #(1 2 3). OrderedCollection withAll: #(4 5) })
    second: (IdentitySet withAll: { 'k' copy. #s. 3 })
    third: (Bag withAll: { 1 -> 2. 1 -> 2. #a -> 'b' })
```

That changed everything: the same serializers gave three bugs.

## Some findings

Here are some of my favourites, each with its minimal reproduction. All of them still reproduce in a
fresh Pharo 13.1 image. [And Pharo 14, where the hunt ran.]

### Microdown: one character

Ume found a 244-character Markdown document that broke Microdown. Shin shrank it to this:

```smalltalk
Microdown parse: '|'.
"SubscriptOutOfBounds: 1 in an OrderedCollection()"
```

A line with just a pipe opens a table, and closing a table starts with `rows first`. No rows, no
first. Its sibling came from a 372-character document:

```smalltalk
Microdown parse: (String cr join: #( '-    i' '- e' )).
"PrimitiveFailed: primitive #basicNew: in ByteString class failed"
```

A list item indented by four spaces, then another item: the parser copies from the previous item's
indentation, which is past the end of the new line.

### Regex: three ways to say "oops"

All three should be a `RegexSyntaxError`:

```smalltalk
'::' asRegex.      "SubscriptOutOfBounds: an empty :selector: predicate"
'a{x}' asRegex.    "MessageNotUnderstood: receiver of #- is nil, the bound is not a number"
'[[:]]' asRegex.   "MessageNotUnderstood: receiver of #asInteger is nil, reads past the end"
```

Fun detail: `':a'`, `'a{2,1}'` and `'a{'` are all rejected properly. The fuzzer found exactly the
three shapes nobody tried.

### Zinc: a header without a slash

```smalltalk
ZnMimeType fromString: 'text'.
"PrimitiveFailed: primitive #basicNew: in ByteString class failed"
```

`copyFrom: main size + 2 to: ...` asks for a string of negative size. The same thing happens when an
HTTP request arrives with `Content-Type: text`, so it's reachable from the network. Base64 has the
same shape:

```smalltalk
ZnBase64Encoder new decode: '=='.     "PrimitiveFailed"
```

### NeoJSON: numbers that change on the way back

```smalltalk
NeoJSONReader fromString: '1e-2'.     "(1/100), a Fraction"
NeoJSONReader fromString: '1.0e-2'.   "0.01"
```

A number with a negative exponent but no decimal point becomes a Fraction. Write it back and it comes
out as a float, so `[1e-7]` doesn't survive a round trip. And on the writing side:

```smalltalk
NeoJSONWriter toString: Float nan.    "'Float nan'"
```

That's Smalltalk, not JSON. NeoJSON itself can't read it back.

### STON: a Bag that can't come home

```smalltalk
STON fromString: (STON toString: (Bag with: 1 -> 2)).
"MessageNotUnderstood: Association >> #adaptToNumber:andSend:"
```

STON writes that Bag as `Bag{1:2:1}`, and there's no way to tell the element `1->2` from the count
`2:1`. Malformed STON also escapes as programming errors instead of `STONReaderError`:

```smalltalk
STON fromString: '1/0'.         "ZeroDivide"
STON fromString: 'Time[12]'.    "MessageNotUnderstood: SmallInteger >> #readStream"
STON fromString: '[[1],@21]'.   "KeyNotFound: key 21"
```

### Fuel: a Set that loses its element

```smalltalk
| copy |
copy := FLMaterializer materializeFromByteArray:
    (FLSerializer serializeToByteArray: (Set with: (Set withAll: #(1 2 3)))).
copy includes: copy anyOne.     "false"
```

A Set that can't find its own element. And not always: run it 100 times and it fails about half of
them (51 in my last try), depending on identity hashes. It looks like the outer Set is rebuilt before
the inner one is filled in, so the inner Set sits in the slot of an *empty* Set's hash. That's the
kind of bug that costs someone a whole afternoon.

### deepCopy: same story, no serializer needed

```smalltalk
| set copy |
set := IdentitySet with: 'k' copy.
copy := set deepCopy.
copy includes: copy anyOne.     "false"
```

`deepCopy` copies the elements (new objects, new identity hashes) but keeps the old hash table.
`veryDeepCopy` rehashes and works.

### Equality: it depends on who asks

```smalltalk
#[97] = 'a'.                                            "true"
'a' = #[97].                                            "false"

(1 to: 3) = #(1 2 3).                                   "true"
(1 to: 3) hash = #(1 2 3) hash.                         "false"
(Set withAll: #(1 2)) = (IdentitySet withAll: #(1 2)).  "true, with different hashes"
```

The first one breaks symmetry. The others break the rule every hashed collection relies on: equal
objects must have equal hashes. Put `#(1 2 3)` in a Set and ask it for `(1 to: 3)`: not found.

### storeString: code that doesn't compile

```smalltalk
(#+ -> 4) storeString.      "'(#+->4)': #+-> is read as one symbol"
(1 @ -0.0) storeString.     "'((1@-0.0))': read as the binary selector #@-"
```

`storeString` promises Smalltalk code that rebuilds the object. Here the code doesn't even parse the
way it was meant to.

## All 31

Every candidate was replayed in a fresh image without the fuzzer, shrunk, and checked by hand against
the code and the issue trackers. Known bugs and things that are like that on purpose were dropped.
What survived:

| Where | Bugs | Crashes | Wrong answers | Hangs |
| --- | ---: | ---: | ---: | ---: |
| Kernel (`asFloat`, `storeString`) | 4 | | 4 | |
| Compiler | 2 | 2 | | |
| Regex | 3 | 3 | | |
| Zinc | 5 | 2 | 3 | |
| NeoJSON | 2 | | 2 | |
| STON | 5 | 4 | | 1 |
| Fuel | 1 | | 1 | |
| Collections | 5 | 1 | 4 | |
| Microdown | 2 | 2 | | |
| VM | 2 | | 2 | |
| **Total** | **31** | **14** | **16** | **1** |

"Crash" means the library raises a programming error where it should raise its own; "wrong" means it
quietly answers something wrong.

<details>
<summary>The 31, one line each</summary>

| # | Where | What | Kind |
| ---: | --- | --- | --- |
| 1 | Kernel | `LargeNegativeInteger>>asFloat` rounds the wrong way | wrong |
| 2 | Compiler | malformed radix literals (`16rs`) | crash |
| 3 | Compiler | `<primitive: :=` | crash |
| 4 | Regex | `'::' asRegex` | crash |
| 5 | Regex | `'a{x}' asRegex` | crash |
| 6 | Regex | `'[[:]]' asRegex` | crash |
| 7 | Zinc | Content-Type without a slash, also from `ZnRequest readFrom:` | crash |
| 8 | Zinc | Base64 with more padding than data | crash |
| 9 | Zinc | UTF-16: byte order mark honoured anywhere | wrong |
| 10 | Zinc | UTF-16: lead surrogate swallows the next character | wrong |
| 11 | Zinc | UTF-16: lone trail surrogates accepted | wrong |
| 12 | NeoJSON | `1e-2` read as a Fraction | wrong |
| 13 | NeoJSON | infinity and NaN written as Smalltalk code | wrong |
| 14 | STON | out-of-range reference | crash |
| 15 | STON | zero denominator | crash |
| 16 | STON | `Time[12]` and friends | crash |
| 17 | STON | 16 characters make the reader loop forever | hang |
| 18 | STON | a Bag holding an Association can't be read back | crash |
| 19 | Microdown | a line that is just `|` | crash |
| 20 | Microdown | list item indented by four spaces | crash |
| 21 | Fuel | a Set holding a collection loses it | wrong |
| 22 | Collections | `deepCopy` of IdentitySet and IdentityDictionary | wrong |
| 23 | Collections | Interval = Array, different hashes | wrong |
| 24 | Collections | Set = IdentitySet, different hashes | wrong |
| 25 | Collections | ByteArray = String, but not the other way | wrong |
| 26 | Collections | NaN key breaks Dictionary printing | crash |
| 27 | Kernel | `storeString` of `1 @ -0.0` | wrong |
| 28 | Kernel | `storeString` of `#+ -> 4` | wrong |
| 29 | Kernel | `storeString` of symbols like `#¥` | wrong |
| 30 | VM | JIT comparison of large integers with floats | wrong |
| 31 | VM | `0 bitShift: 64` | wrong |

</details>

[Bug 17 (the STON hang): keep its input out until the STON maintainer has a fix.]

## A few things I took home

**Generate objects, not just bytes.** Same libraries, same fuzzer. The only change between "nothing"
and three serializer bugs was giving Mate richer graphs.

**Half the bugs don't crash.** 16 of the 31 answer something wrong with a smile. No fuzzer sees those
unless you tell it what "right" means. Writing the property is the real work.

**Small inputs or it didn't happen.** Nobody reads a 372-character reproducer. Every bug above fits in
a line or two because Shin went first.

## What now

Every bug has a draft issue with the cause, a fix idea and the exact campaign that found it, and
they're on their way to Pharo, Zinc, NeoJSON, STON, Fuel, Microdown and the VM. A few of the fixes are
one line. [Links to the issues once they're filed.]

And the campaigns are still around. The object graph ones live in `PerfUMateCampaigns` (`ston`,
`fuel`, `copying`, `equality`, `printing`), and PerfUMate's own GitHub Action runs them every night.
In 3 minutes each, they find 8 of the 11 graph bugs again. The three they miss tell you where
PerfUMate still has to grow: Mate builds trees, so no cycles (the STON hang); the examples have no
dictionaries (the NaN keys); and the `1 @ -0.0` Point gets generated, but another failure in the same
inputs is reported first. [Link to PerfUMate.]

That's EP 1. If you know a corner of Pharo that deserves a hunt, tell me: I'm curious what's hiding
in there.
