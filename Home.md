# Scala Macros Survey

# References

## Introduction

- Eugene's early presentations:
  - [What are macros good for?](http://scalamacros.org/paperstalks/2014-02-04-WhatAreMacrosGoodFor.pdf)
  - [Macros vs Types](http://scalamacros.org/paperstalks/2014-03-01-MacrosVsTypes.pdf)
  - [Philosophy of Scala Macros](http://scalamacros.org/paperstalks/2013-09-19-PhilosophyOfScalaMacros.pdf)
  - good for historical perspective, motivation
- Documentation at http://docs.scala-lang.org/overviews/macros/overview.html
  - AFAICT, you must use the Contents bar to the right to navigate sections.
- Paper: (Two Approaches to Portable Macros)[https://infoscience.epfl.ch/record/231413/files/gestalt.pdf]
  - explains many of the headaches of current Scala low-level macro system
  - candidate for a better low-level (or medium-level?) macro system
- Paper: (Unifying Analytic and Statically-Typed Quasiquotes)[https://infoscience.epfl.ch/record/232427/files/%5Bv.2.10%5D%20qq_unif_popl18.pdf]
  - see [MetaML](https://digitalcommons.ohsu.edu/cgi/viewcontent.cgi?article=1246&context=csetech) for an introduction to multi-stage programming with typed quasiquotation
  - candidate for a foundation of a high-level macro system

## Misc References
- SIP 28/29: http://docs.scala-lang.org/sips/pending/inline-meta.html
- http://scalamacros.org/
  - http://scalamacros.org/paperstalks/2016-12-08-Scalax.pdf
- http://scalameta.org/
- http://docs.scala-lang.org/
  - http://docs.scala-lang.org/overviews/macros/roadmap.html
  - http://docs.scala-lang.org/overviews/quasiquotes/intro.html
  - http://docs.scala-lang.org/overviews/macros/bundles.html
  - http://docs.scala-lang.org/overviews/macros/changelog211.html
    - 16: knownDirectSubclasses is broken  
      cf Racket two-pass expansion? make explicit?
- https://github.com/scalamacros/macrology201 (hub)
  - links to more stuff:
  - http://scalamacros.org/paperstalks/2014-02-04-WhatAreMacrosGoodFor.pdf
  - http://scalamacros.org/paperstalks/2014-03-01-MacrosVsTypes.pdf
  - http://scalamacros.org/paperstalks/2013-09-19-PhilosophyOfScalaMacros.pdf
  - http://scalamacros.org/paperstalks/2014-03-02-RethinkingScalaMacros.pdf
  - http://citeseerx.ist.psu.edu/viewdoc/summary?doi=10.1.1.308.880
  - https://github.com/amirsh/master-thesis

Olaf:
- http://scala-lang.org/blog/2017/10/09/scalamacros.html
- https://contributors.scala-lang.org/t/whitebox-def-macros/1210

Misc
- https://github.com/scalameta/paradise
- https://www.tutorialspoint.com/scala/
- http://www.warski.org/blog/2012/12/starting-with-scala-macros-a-short-tutorial/
- http://www.bbartosz.com/blog/2016/01/23/scala-macros-part-1/
- https://www.safaribooksonline.com/blog/2013/12/20/scala-macros-that-wont-kill-you/
- http://blog.xebia.com/compile-time-evaluation-scala-macros/
- http://imranrashid.com/posts/learning-scala-macros/

----

# My Notes
- [Squid](Squid)
- [Syntax Trees](Syntax-Trees)

- [Notes on SIP 28-29: Inline/Meta & Appendices](SIP-28-29-Inline-Meta)
- [Notes on Burmako slides 2013-2014](Burmako-Slides)
- [Notes on "Two Approaches ..." paper (2017)](2017-Two-Approaches)

----

# Misc notes

## Ideas for Examples from Racket

parser generators, compilation of other kinds of automata

cf "the web-server language", serializable closures and continuations
- also similar to `async/await`, deep code traversal
