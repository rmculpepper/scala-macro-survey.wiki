# SIP 28/29 Inline Meta

References:
- main: http://docs.scala-lang.org/sips/pending/inline-meta.html
- appendix A (def macros: feature interaction): https://gist.github.com/xeno-by/e26a904051a171e4bc8b9096630220a7
- appendix B (def macros: macro expansion): https://gist.github.com/xeno-by/5dde62aedcc23afc85ecf4d795ac67c2
- appendix C (scala.meta: high-level overview): https://gist.github.com/xeno-by/9741ce7532cb30368b3753521bbfce4e

----
# Main SIP

Summary of changes:
1. macro support decomposed into two new language features: `inline` defs and `meta` expressions
2. macros use `scala.meta` rather than `scala.reflect`
3. lost or out of scope: whitebox macros, macro annotations, some compile-time APIs

## Objections

### inline reduction order

Inline reduction is outermost-inward (as opposed to previous macro expansion, which is innermost-outward). But when applied to macros, that breaks "deep analysis" macros like `spore`. Consider a spore that contains an inner macro call that introduces a free reference to an enclosing variable (possibly through the use of implicits).

### inline/meta decomposition

The proposal tries to decompose macros into two features: `inline` defs and `meta` expressions. But macros require behavior that is not just the composition of the behaviors of the two forms.

If `C` is an expression-holed context, then it should be the case that `C[e] = C[identity(e)] = C[(() => e)()]`. But this principle is violated if only immediate `meta` forms act as macros, when `C` is `inline def m(<args>) = []`.

### pow example

Is constant folding specified by language? If not, this should be undefined behavior. (cf Macro Writer's Bill of Rights)

----
# Appendix A (def macros: feature interaction)

re macros inside of types inside of terms => scope extrusion problems?

re macro constructors: seems like factory methods might be good enough

re partial applications of macros: unclear

----
# Appendix B (def macros: macro expansion)

Why not formalize a representative fragment of Scala type system, including implicit explication and macro expansion?

Q (double check): Suppose that `m(e)` introduces a local implicit. Can that implicit affect `e`? (I think no, since expansion and explication is innermost-outward.) If it could, and if that implicit can refer to a local variable, that might be a problem for eg the `spore` macro.

----
# Appendix C (scala.meta: high-level overview)

## Clarify: AST, Mirror meanings

The meaning of ASTs and Mirrors is underspecified. (The types need Date-style "type predicates".)

A compiler might have several different notions of AST corresponding to different stages of compilation. For example:
- representing surface syntax
  - some correlation with surface syntax is useful for reporting errors (eg source locations)
- after typechecking (and implicit explication)
  - type information can be stored "in band" vs "out of band"; 
    for example, a surface ref `X` could be represented by an AST `z.y.X`
    or by an AST `X` with a resolve field/method that returns `z.y.X`
  - and macro expansion (innermost-first order of expansion documented in appendix, seems most reasonable)
- after other built-in desugarings (eg for loops to method calls?)
  - cf Chez "cp0"?

Likewise, the Mirror represents information about the context, but what information?
- What definitions are visible? (eg for methods like `KnownDirectSubclasses`) (cf Flatt "You want it *when*?")
  - only definitions in transitive closure of compilation-unit dependence graph (well-defined?)
  - any definition that happens to have been encountered by compiler (nondeterministic?)
- What about global state? (ie, what side effects due to macros are visible?)

At the file level, we can phrase these questions as follows: given `scalac a.scala b.scala` *where neither file imports from the other*, are facts about the compilation of `a.scala` visible to macros used in `b.scala` (or vice versa)? Likewise for different levels of granularity.

*Idea*: Mirror could offer managed (transaction-like?) state. That might help compilers expose a more deterministic compile-time state. (But only be reducing effect visibility---is that a relevant problem?). Also, tools (eg IDEs) could track reads and writes, avoid unneeded re-expansions on changes.
