# Syntax Trees

A macro receives "syntax trees" representing its argument expressions. But a compiler might have many notions of "syntax tree" corresponding to different stages of compilation. Furthermore, it might be the case that none of the compiler's notions of trees make a good macro API.

Let's say `Tree` to refer to the type received by macros and `IRTree` to refer to the compiler's internal representation(s).

The `Tree` type should be
- as **simple as possible** to use
- while being **able to express** what macro writers want to express
- and while being **feasible to implement**

Simplicity:
- immutable objects (or at least the appearance thereof; see laziness proposal under Implementation)
  - no (exposed) parent links (cf JavaScript and DOM objects?)
- variants (subtypes?) for syntax concepts, not specific roles
  - eg `Variable`, not `VariableReference` vs `VariableBinding`

## What Does the `Tree` Type Represent?

What notion (stage?) of syntax tree does the type represent?
- concrete syntax
- after type elaboration and implicit explication
- after other desugaring passes
  - `for` to method calls
  - `inline` expansion, if supported?
  - others? (cf Chez cp0?)
Do we guarantee an answer or allow a range?

Benefits of later stages:
- tree matching has fewer cases to handle
Disadvantages of later stages:
- further from original code
- Does `quasiquote` also desugar? (on construction? on matching?)

Spectrum of "what was said" vs "what was meant"
- Preserve source location, other surface info?
- Does the `Tree` type distinguish eg `x.length` from `x.length()`?
- (If `Tree` is after `for` desugaring) Is desugared code marked as originally being `for` expression?

## Implementation thoughts

The "Two Approaches" paper talks about two ways of implementing `Tree` type: *translation* (deep copy) and *view patterns* ("extractors").

A third possibility is to translate to a distinct type but translate children lazily. IIUC, this could be combined with view patterns for convenience.
- could support "out of band" information available via methods but not by pattern matching
- could support auxiliary, non-overlapping patterns for extra information
  - eg `q"x.y(z)"` could match both `MethodCall(target,method,args)` and
    `AtSourceLoc(file,line,col,MethodCall(target,method,args))`

