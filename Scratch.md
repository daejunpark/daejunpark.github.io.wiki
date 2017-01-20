 * injective function symbols; constructor terms
 * partial arrays, empty array, or finite arrays
 * support array property fragment theory in prover frontend
 * assoc-comm matching vs map operators (store/select)

----

 * algorithm of equivalence check; correctness proof
 * non-determinism
   * random, malloc, heap graph isomorphism
   * non-deterministic function calls in lockstep
   * non-deterministic function calls in different places
   * pairing locations vs symbolic equivalence
   * return random() vs return random()
   * return malloc() vs malloc(); return malloc()
   * p = malloc(); *p = 1; q = malloc(); *q = 2 vs a = malloc(); *a = 1; b = malloc(); *b = 2
   * p = malloc(); *p = 1; q = malloc(); *q = 2 vs a = malloc(); *a = 2; b = malloc(); *b = 1
 * llvm/x86 semantics features
 * benchmark program features

----

 * in symbolic execution, non-deterministic program is not special. or, deterministic program becomes non-deterministic. but by nature, symbolic execution can reason about non-determinism very well.
 * two types of non-determinism:
   * don't-care: malloc: we can handle by synchronization points
   * don't-know: choice: by symbolic execution
 * trace-equivalence vs branching-equivalence:
   * we can support both, and even more flexibility by controlling syntonization point
   * trace-equiv: synchronization points only in the beginning and in the end only.
   * branching-equiv: synchronization points in each branches.
   * ???? may not be true...

