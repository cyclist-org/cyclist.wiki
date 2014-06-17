# The Cyclist framework and provers

Cyclist is two things:

* A framework for building sequent-style theorem provers (automatic or interactive) that employ _cyclic proof_.
* A collection of theorem provers for various logical fragments that make use of inductively defined predicates: 
  1. A fragment of first-order logic with inductive predicates.
  2. The _symbolic heap_ fragment of separation logic with inductive predicates.
  3. A termination prover for goto programs with preconditions in the previous fragment.
  4. A safety-or-termination prover for while programs with preconditions as above.
  5. An abductive prover for while programs as above, that discovers inductively defined preconditions for safety or termination.
  6. A satisfiability checker for inductive definitions in the symbolic heap fragment (not tied to cyclic proof).
 
    