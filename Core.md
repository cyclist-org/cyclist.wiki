**Cyclist** provides a framework for writing cyclic theorem provers for any logic in `OCaml`.

This is done by constructing a *sequent* module `Seq` defining a sequent type and associated functions.

Feeding the `Seq` module to the `Prover.Make` functor produces a module which provides, among other functions, one for performing iterated depth-first proof search, but where cycles may be produces in the proof graph.