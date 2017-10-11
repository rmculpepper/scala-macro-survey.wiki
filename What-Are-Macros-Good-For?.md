# What Are Macros Good For? (Burmako 2014 slides)

Reference: http://scalamacros.org/paperstalks/2014-02-04-WhatAreMacrosGoodFor.pdf

TODO: read about "type macros", "annotation macros" (not in 2.10, 2.11)

Examples:
1. `createArray`: `specialized[T]` avoids boxing
   - no analysis of args, just variation of polymorphism-by-duplication
   - TODO: read "Macro-Based Scala Parallel Collections"
2. `h2db`: read database schema at compile-time (yikes!), generate ORM
   - TODO: read about "Specs2" (similar macro usage?)
   - security? sandboxing?
3. "materialization", seems like Haskell `deriving`
   - explicit and implicit versions
4. "advanced type signatures"
   - Q: example suggests session types, but not clear how macros can do that
5. "advanced static checks", spores
   - deep code traversal
6. "language virtualization"
   - DSL-as-string, LINQ, etc
7. "internal DSLs", seems to be about local CPS?
   - TODO: read SIP-22 (Async)
   - seems to be doing deep code traversal
8. "external DSLs", static checking/transformation of format strings

Q: Blackbox vs whitebox: IIUC 1 is BB, 2 is WB, 3 is BB, ...
