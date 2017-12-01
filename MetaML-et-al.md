# (MetaML)

# (Lambda-Circle)

# (FreshML) A Metalanguage for Programming with Bound Names Modulo Renaming by Pitts and Gabbay

# (Pure FreshML) Static Name Control for FreshML by Pottier

paper: http://cristal.inria.fr/~fpottier/publis/fpottier-pure-freshml.pdf

FreshML is *impure*: can observe freshening effect. Define operational semantics so that stuck on `fresh a in v` where `v` has free occurrences of the atom `a`. Then add proof system based on SAT such that if proof system approves a program, program doesn't get stuck. The proof system talks about sets of atoms, empty intersections, etc.

Lumping all context into the "stack" seems needlessly opaque.

# Environment Classifiers by Taha and Nielsen
