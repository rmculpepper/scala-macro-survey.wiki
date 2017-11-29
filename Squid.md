# Unifying Analytic and Statically-Typed Quasiquotes (Lionel Parreaux, Antoine Voizard, Amir Shaikhha, Christoph Koch)

Like MetaML, lambda-circle, etc but with better type-environment handling.

The type `code[T, C]` represents an expression of type `T` in context (type environment) `C`, where `C` is a "structural type"(?), kind of like a record type. Opening a lambda expression (of type `code[T=>S, C]`) by matching it against `code"{ x:T => $body }"` binds `body` to a `code[S, C{x:T}]`.

Macros would be implemented by transformers polymorphic in the context argument (because they receive open terms, where the context depends on the macro use site).

(TODO: compare with FreshML and other nominal-logical approaches. Is it fundamentally important that in Squid the free name is supplied in the pattern rather than freshly generated?)

# Issues and Open Questions

## Contexts and polymorphism

Olaf says structural types are not record types. What's the difference? Is it important?

If we fetch the body of a `code[S=>T,C]` lambda-expression and get the `code[T,C{x:S}]` body, does `C{x:S}` mean that `x` must not already belong to `C`? Can we mistakenly collapse distinct bound variables of the same type? (IIUC if they have different types we'd get a type error... verify.) (Maybe allowing this is why Squid is simpler than Romeo.)

## Coverage

What fraction of macro use cases does it handle?

### Defs, Traits, Objects, etc

Olaf says one major missing piece is ability to generate (anonymous?) objects. But it seems likely that Squid can be easily extended with defs, objects, etc as long as the def names and types are fixed. That is, `code"... def f() = $e ..."` is okay, but `code"... def $name() = $e ..."` is not okay. That restricted support might be sufficient for most macros in practice.

Longer-term, maybe types for def, traits, etc could be modeled in Squid directly. But there are the following challenges:
1. defs have complicated types (overloading etc)
2. def arg names matter, unlike local variable names; in particular, they can be used as keyword/labeled arguments, so they can't be renamed (or at least, it's more complicated; cf Racket class internal/external names)
3. are object etc types and scoping rules representable using Scala types? (by comparison, without structural/record types, the type environment wouldn't be representable)
4. ...?

## Interactions with implicits

By default, quasiquotations are elaborated with the quasiquote-site implicit environment.

Q Can the implicit environment contain bindings that the use-site does not? (ie a kind of scope extrusion)

In general, macros probably want use-site implicit env. Two thoughts for that:
1. Add implicit arguments to macro signature. (But this only works if implicits are fixed, implicit types depend only on argument types.)
2. Add API to instantiate implicits using use-site implicit env (TODO: signature?)

----
# Brainstorming about extensions

## Fixed-interface Traits/Objects/etc

Straightforward?

## Declarations

Add a type `decls[D,C]` where `C` represents the context as before and `D` represents the declared names and their types. For example, `code"val x : Int = 5; val y : T = ..."` would have type `code[{x:Int,y:T},C]`.

Problems:
- What about method decls?
  - Need type corresponding to method type, but method types are very complicated in their full generality.
    - overloading
    - method args are meaningful, can be used as keyword arguments
  - Does `def x : T = ...` say `x` has an "ordinary type" or a "method type" or both?
- What about type decls?

Note: Distinguish *solvable* vs *directly/easily encodable in Scala types*.
