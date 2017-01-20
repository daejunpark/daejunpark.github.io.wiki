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
   * trace-equiv: single synchronization points (by merging all states) for each program points
   * branching-equiv: multiple synchronization points in each branches (program points)
   * e.g.,
     * T1 = { x-a->y, y-b->z1, y-b->z2 }, T2 = { x'-a->y1', x'-a->y2', y1'-b->z1', y2'-b->z2' }
     * x ~ x', y ~ y1' = y2', z1 = z2 ~ z1' = z2'
     * T1 is trace-equiv to T2, also branching-equiv, not graph-isomorphic
     * T1 == T2 in synchro: (x,x'), (y,{y1',y2'}), ({z1,z2},{z1',z2'})
     * T1 == T2 in synchro: (x,x'), (y,{y1',y2'}), (z1,z1') (z2,z2')
     * T1 == T2 in synchro: (x,x'), (y,y1') (y,y2'), ({z1,z2},{z1',z2'})
     * T1 != T2 in synchro: (x,x'), (y,y1') (y,y2'), (z1,z1'), (z2,z2')
   * e.g.,
     * T1 = { x-a->y, y-b->z, y-c->w }, T2 = { x'-a->y1', x'-a->y2', y1'-b->z', y2'-c->w' }
     * x ~ x', y ~ y1' = y2', z ~ z'
     * T1 is trace-equiv to T2, not branching-equiv
     * T1 == T2 in synchro: (x,x'), (y,{y1',y2'}), ({z,w},{z',w'})
     * T1 == T2 in synchro: (x,x'), (y,{y1',y2'}), (z,z') (w,w')
     * T1 != T2 in synchro: (x,x'), (y,y1') (y,y2'), ({z,w},{z',w'})
     * T1 != T2 in synchro: (x,x'), (y,y1') (y,y2'), (z,z'), (w,w')
