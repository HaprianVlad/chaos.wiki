The new partitioning trade-off consists in creating partitions of same edge-set +vertex-set size. This will create better balanced vertex sets and worse balanced edge sets.

We run pagerank on RMAT28 with 1 partition per machine.

**1.** Scatter

a) average barrier time: 17s (with 11s the min and 26s the max) v.s. 52s (for the old version where we partition for same edge set size)

Notice that even if we are achieving a much better load balance we still have some barrier time and I think this is because different machines take different time when mapping vertices into super_partitions. For example for the fourth machine we have a 341MB vertex set and 6186MB edge set while for the last machine we have 1245MB vertex set and 5282MB edge set. For the fourth machine the binary search takes only one step for finding the vertex for a source but it has around 900MB more vertices to map than the last machine. Last machine has fewer vertices to map but the the map function takes 3 steps per vertex. Remember that the map function is a binary search in an array of 8 positions.


b) total time: 522s v.s.  654s  (tradeoff vs no-tradeoff)

**2.** Gather

a) average barrier time: 3.73s vs 6s (tradeoff vs no-tradeoff)

b) total time: 317 s vs 340s (tradeoff vs no-tradeoff)

Another thing that I noticed is that for this version the total I/O time is 200s higher than in the  "goal to beat" version (the one with the old partitions and work stealing ).

Total time is around 990s so around 170s slower than the "goal to beat" version but still 100s faster than the version where we partition for same edge set size.

