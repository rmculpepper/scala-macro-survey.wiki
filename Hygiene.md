# Hygienic expansion for Scala

In principle, hygiene should be really easy in Scala, because despite the presence of macros the syntax and binding structure of the language are fixed. The complexity of hygiene for Scheme/Racket is because the macro expander does not know the binding structure a priori, so the representation for an identifier must maintain the information for multiple interpretations (ie, as a reference, as a binder, or as a datum) until the macro expander finally discovers the role the identifier plays.

## Algorithm sketch

This proposal relies a distinction between two kinds of identifier ASTs, which I'll call `ResolvedName` and `UnresolvedName`. The macro arguments contain only `ResolvedName`s. Quasiquotations produce `UnresolvedNames`. IIUC, recent versions already distinguish typed trees from untyped trees (FIXME: nail down details).

The algorithm is simple: When a macro returns a tree, the expander performs alpha-conversion and resolution on it before re-typechecking it. (Perhaps alpha-conversion and re-typechecking can be fused, but it doesn't seem worth the complexity.) Alpha-conversion is a simple recursive function on expressions that takes an auxiliary mapping of unresolved names to resolved names. It has four main cases:
- on an `UnresolvedName`:
  - if the name is in the mapping, it returns the remapped name
  - otherwise, it resolves the name (according to the imports visible at the macro definition)
- on a local variable binding (eg `val`, anonymous function, etc): create a fresh `ResolvedName`s to replace each bound `UnresolvedName`, extend the mapping with each replacement pair, and recur on the body/rest
- on an embedded typed tree: don't recur, just return the tree
- on any other kind of expression: recur on the sub-expressions

## An Example

    import p.{y,T}
    macro def m(e:T):T => T = { q"(y:T => $e)(y)" }

Expansion trace (using the [[-]] indicate typed trees)

       m(y)
    -> m( [[ p.y ]] )                 -- typecheck/elaborate argument
    -> (y : T => [[ p.y ]])(y)        -- macro expansion
    -> [[ (y29 : p.T => p.y)(p.y) ]]  -- alpha-convert/resolve; y29 is a fresh name

That demonstrates that argument references are not captured by macro-introduced bindings.

Making sure that macro-introduced references are not captured by use-site bindings relies on free references being resolved according to the macro definition site's import environment.

## Issues

Should resolution be sensitive to local imports? Suppose that both `A` and `B` have an `X` member of type `T`.

    import A._
    macro def m() : T = { import B._; q"X" }

Should `m()` expand to `A.X` or `B.X`? If the latter, then quasiquotations should close over their lexical import environments. But they may contain nonsensical entries, eg involving local variables of the macro transformer. (Actually, to get `A.X`, the quasiquotation still needs to close over an import set; it's just a different one.)

----
## A bad alternative approach: putting hygiene in quasiquote

Closure implements "hygiene" in quasiquote. It requires local variables to be marked with a sigil (`$`, IIRC); it replaces those with fresh names, and it resolves other identifiers. Adapting the approach *with the "freshening" sigil* might be workable. (How would it interact with use of quasiquote as pattern instead of as expression?)

It would be nice if we could omit the sigil that distinguishes to-freshen from to-resolve names. But then quasiquote doesn't have information to do eager alpha-conversion/resolution. Consider the following example:

    val x = q"List"; q"$x(List => $x)"

Following Scheme's notion of hygiene, this should be equivalent to `List(List => List)`, which is itself (alpha-)equivalent to `List(a => a)`. But that means that quasiquote can't handle alpha-conversion. What would the alpha-converted value of `x` be? The first occurrence of `x` in the second quasiquotation must be resolved, but the second occurrence is bound and must be alpha-converted. Alpha-conversion must be delayed until we have a complete term, and quasiquote has no way of knowing when that happens.
