# 31 bugs in Pharo, found by fuzzing it from the inside

*Draft. Notes in [brackets] are for you, remove them before publishing.*

## Intro

[2 short paragraphs]

Pharo is mostly written in Pharo: its compiler, its collections, its serializers and its web stack
are ordinary Smalltalk code. That makes it a good target for fuzzing from the inside, with tools
that generate Pharo objects, run Pharo code and watch what happens.

In November 2026 we ran two fuzzing hunts on Pharo 14 as part of Termo. They found 31 bugs that we
could not find in any tracker: 20 in libraries and the VM, and 11 in the code that copies,
compares, prints and serializes object graphs. This post explains how the campaigns worked and what
they found.

## The tools

[One paragraph each. Termo is the umbrella; the three tools do the work inside the image.]

Termo is a fuzzing project built around three research tools that started in Pharo:

- **Ume** runs the campaigns. A campaign has seeds, mutators and a property. Ume mutates the
  seeds, runs every input against the target, and keeps the inputs that make progress, guided by
  coverage, execution time or the number of method calls.
- **Mate** generates object graphs from grammars. Instead of bytes, it produces Sets of
  Dictionaries of Points, valid by construction, so the fuzzer reaches code that only runs on
  well-formed objects.
- **Shin** minimizes what Ume finds. It shrank two Microdown crashes from documents of 244 and 372
  characters to `'|'` and 10 characters.

[Optional: one sentence on Termo bringing the same tools to TypeScript, with a link.]

## How the campaigns worked

Every campaign is a property of a library, written as a small Pharo class: "what NeoJSON reads, it
writes and reads back equal", "parsing raises only syntax errors", "the JIT answers like the
interpreter". A bug is an input that breaks the property.

**Hunt 1: libraries and the VM.** 19 campaigns, one per library or VM component. Each ran three
times for 10 minutes, once per guidance mode (coverage of the library's packages, execution time,
method calls): 47 runs, 13.3 million executions. Inputs were mostly text (JSON, STON, regexes,
Markdown, HTTP headers, Smalltalk source), mutated with byte mutators, grammar mutators, and two of
our own that insert format tokens or try all 256 byte values.

**Hunt 2: object graphs.** The first hunt's Fuel and STON campaigns found nothing: Mate had only one
small class to learn from. So for the second hunt Mate generated *recipes* for graphs, and a builder
turned them into real objects through public API only (`add:`, `at:put:`, `Date year:month:day:`).
The graphs mix every collection kind, Associations, Points, Intervals, dates, strings, symbols, byte
arrays, every kind of number (NaN and infinities too), shared references and cycles. Five campaigns,
each with one property:

| Campaign | Property |
| --- | --- |
| Fuel | a graph survives serialization with the same meaning, and its hashed collections still find their elements |
| STON | the same, through `STON toString:` and `STON fromString:` |
| Copying | `deepCopy` and `veryDeepCopy` keep the meaning; `veryDeepCopy` shares nothing mutable |
| Equality | `=` never raises, is symmetric, and equal objects have equal hashes |
| Printing | every object prints, and its `storeString` compiles back to an equal object |

"The same meaning" was checked on a canonical description of the graph, so a Set coming back in a
different order does not count as a change. 20 runs of 10 minutes, about 428,000 executions.

**Triage.** Every finding was replayed in a fresh image without Ume, minimized with Shin where
useful, and checked by hand against the code and the trackers. Known bugs (pharo#17277, pharo#17352),
deprecated methods and harness artifacts were dropped.

## What we found

[Keep the table; pick 3 or 4 highlights to show with code.]

| # | Where | Bug | Kind |
| ---: | --- | --- | --- |
| 1 | Cog JIT | comparing a SmallInteger above 2^53 with a Float gives a different answer once the method is jitted | wrong result |
| 2 | LargeIntegers plugin | `0 bitShift: 64` is a LargePositiveInteger not equal to 0 | wrong result |
| 3 | Kernel | `LargeNegativeInteger>>asFloat` rounds some values the wrong way | wrong result |
| 4 | Compiler | malformed radix literals (`16rs`) raise MessageNotUnderstood in the parser | crash |
| 5 | Compiler | `<primitive: :=` raises MessageNotUnderstood | crash |
| 6 | Regex | `'::' asRegex` raises SubscriptOutOfBounds | crash |
| 7 | Regex | `'a{x}' asRegex` raises MessageNotUnderstood | crash |
| 8 | Regex | `'[[:]]' asRegex` raises MessageNotUnderstood | crash |
| 9 | Zinc | a Content-Type without a slash raises PrimitiveFailed, also from `ZnRequest readFrom:` | crash |
| 10 | Zinc | Base64 decoding with more padding than data raises PrimitiveFailed | crash |
| 11 | Zinc | the UTF-16 decoder honours a byte order mark anywhere in the data | wrong result |
| 12 | Zinc | the UTF-16 decoder accepts a lead surrogate without a trail surrogate, swallowing the next character | wrong result |
| 13 | Zinc | the UTF-16 decoder accepts lone trail surrogates | wrong result |
| 14 | NeoJSON | `1e-2` is read as a Fraction, so the value changes on a write and read | wrong result |
| 15 | NeoJSON | infinity and NaN are written as Smalltalk code, not JSON | wrong result |
| 16 | STON | an out-of-range reference raises KeyNotFound | crash |
| 17 | STON | a zero denominator raises ZeroDivide | crash |
| 18 | STON | `Time[12]` and similar raise MessageNotUnderstood | crash |
| 19 | Microdown | a line that is just `|` raises SubscriptOutOfBounds | crash |
| 20 | Microdown | a list item indented by four spaces followed by another item raises PrimitiveFailed | crash |
| 21 | Fuel | a Set holding a collection cannot find it after materialization | wrong result |
| 22 | STON | 16 characters make the reader loop forever | hang |
| 23 | STON | a Bag holding an Association cannot be read back | crash |
| 24 | Collections | `deepCopy` of an IdentitySet or IdentityDictionary loses its elements | wrong result |
| 25 | Collections | an Interval equals an Array with a different hash | wrong result |
| 26 | Collections | a Set equals an IdentitySet with a different hash | wrong result |
| 27 | Collections | `#[97] = 'a'` but not `'a' = #[97]` | wrong result |
| 28 | Collections | a NaN key breaks printing a Dictionary and iterating an OrderedDictionary | crash |
| 29 | Kernel | the `storeString` of `1 @ -0.0` does not compile | wrong result |
| 30 | Kernel | the `storeString` of `#+ -> 4` does not compile | wrong result |
| 31 | Kernel | the `storeString` of symbols like `#¥` does not compile | wrong result |

In short: 14 crashes (a programming error where the library should raise its own error), 16 wrong
results with no error at all, and one hang. None crashes the VM.

[Highlights, a few lines each:]

**The JIT disagrees with the interpreter (1).** The same method answers `true` twice and then
`false`, once Cog has compiled it. It is the bug OpenSmalltalk-VM fixed in 2019.

```smalltalk
(1 to: 4) collect: [ :i | CmpProbe new gt: 9007199254740993 with: 9007199254740992.0 ].
"#(true true false false)"
```

**A Set that loses its elements (21).** Fuel rebuilds the outer Set before filling the inner one,
so the inner Set sits in the slot of an empty Set's hash. Whether it fails depends on identity
hashes: about half the time.

```smalltalk
copy := FLMaterializer materializeFromByteArray:
    (FLSerializer serializeToByteArray: (Set with: (Set withAll: #(1 2 3)))).
copy includes: copy anyOne.     "false"
```

**Equality that is not symmetric (27).**

```smalltalk
#[97] = 'a'.     "true"
'a' = #[97].     "false"
```

**Shin at work (19).** Ume found a 244-character Markdown document that crashed Microdown; Shin
reduced it to one character.

```smalltalk
Microdown parse: '|'.     "SubscriptOutOfBounds"
```

[Do not show the input of bug 22 until the STON maintainer has a fix: describe it only.]

## What we learned

[3 or 4 points, one short paragraph each]

- **Generating objects, not bytes, is what found the second half.** The first hunt's Fuel and STON
  campaigns found nothing; with graphs built from every collection kind, the same libraries gave 3
  bugs.
- **Properties beat crash detection.** 16 of the 31 bugs raise no error at all. Only a property
  ("reads back equal", "equal objects have equal hashes") shows them.
- **The guide matters.** [If you have it: which guidance mode found which bugs.]
- **Minimization makes a report readable.** Every bug above fits in one or two lines because Shin
  shrank the input first.

## What's next

[Status of the reports; link to the issues once filed.]

Every bug has a draft issue with its cause, a suggested fix and the configuration that found it,
and we are sending them to the Pharo, VM, Zinc, NeoJSON, STON, Fuel and Microdown projects. Several
fixes are one or two lines.

We also wrapped Ume, Mate and Shin behind one API, PerfUMate, so a campaign is a few lines instead
of a set of classes. Rewritten with it, the hunt 2 campaigns found 8 of the 11 graph bugs again in 3
minutes each. [Link to PerfUMate.]
