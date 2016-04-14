The new partitioning trade-off consists in creating partitions of same edge-set +vertex-set size. This will create better balanced vertex sets and worse balanced edge sets.

We run pagerank on RMAT28 with 1 partition per machine.

**1.** Scatter

a) average barrier time: 17s (with 11s the min and 26s the max) v.s. 52s (for the old version where we partition for same edge set size)

b) total time: 522s v.s.  654s  (tradeoff vs no-tradeoff)

**2.** Gather

a) average barrier time: 3.73s vs 6s (tradeoff vs no-tradeoff)

b) total time: 317 s vs 340s (tradeoff vs no-tradeoff)

Another thing that I noticed is that for this version the total I/O time is 200s higher than in the  "goal to beat" version (the one with the old partitions and work stealing ).

Total time is around 990s so around 170s slower than the "goal to beat" version but still 100s faster than the version where we partition for same edge set size.

