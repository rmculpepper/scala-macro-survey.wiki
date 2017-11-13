# Two Approaches to Portable Macros (Fengyun Liu & Eugene Burmako 2017)

Idea: Could also address performance by lazy translation from compiler-private ASTs to macro-API ASTs.

Hygiene: cf Closure's approach? When desugaring quasiquotation, fully-qualify all references. See also [Hygiene](Hygiene).
