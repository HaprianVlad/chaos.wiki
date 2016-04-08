In order to confirm our intuitions we do the following experiments:

**1.**
Run pagerank on an undirected graph. This should produce the same number of updates for each partition. Because partitions have same number of edges the unbalancing phenomenon (big barrier times) should disappear. 

Average barrier time: 450s(pagerank directed old partitions), 95.76s (pagerank directed), 100 s (pagerank undirected). ( This proves the contrary of what we expected.)

Notice that running time are not important here as the 2 graphs have different number of edges, but we indeed observe that the time taken by the undirected version is 2 times higher which is as expected.

**2.**
We mesure the scatter gather time and barrier time and compare with the old version of CHAOS (work stealing off) by running pagerank on rmat28 with 8 partitions.

Results: 634.8s / 759s (scatter time new/old), 351.7s / 241s  (gather time new/old), 49.27s / 380s (scatter barrier time new/old), 7.03s / 67s (gather barrier time new/old), 2s / 2s (init barrier time new/old), 0.1s / 0.1s(shut_down barrier time new/old), 36.75s / 2s (other barrier time new/old) (*).

We observe a decrease of the barrier time for the new partitioning mode. This suggests that the new partitioning scheme achieves better load balance. Still we have big barrier times for the scatter phase. 

We expect to see an increase of barrier time for the gather phase in the new version and a decrease in the scatter phase (as the new partitioning mode implies balanced partitions during scatter).


**3.**
We activate the work stealing during gather phase (if too difficult to implement we might take in account using old partitions during gather with work stealing on) 

**Questions:**

1. Why first gather and then scatter?

2. what could be the impact of vertex stripping?

3. Dont forget to remove barriers for state load and state store for benchmarks

**Ideas:**

**1.** 
The big barrier time during scatter might be explained by the fact that super partitions have different vertex set sizes, so the binary search of super partitions takes different times for different super partitions. We know that in rmat28 the node degrees are decreasing with the increase of the vertex id. This makes the new partitioning scheme two have very unbalanced vertex sets as follows: (SP0: 1.124.841, SP1: 6.143.288, SP2: 10.764.528, SP3: 19.716.104, SP4: 31.460.168, SP5: 48.239.777, SP6: 34.136.351, SP7: 116.850.399). Notice that the vertex set of the last super partitions is the biggest one. Taking a look at the distribution of the barrier time between machines we observe that the last machine has always almost 0 barrier time (as it needs to search the correspondent super partition for much more vertices than the others). This gives us strong evidence that the unbalanced vertex sets and the binary search time needed for a super partition is the cause of high barrier times.

**2.**
Since we are doing binary search *over intervals and not inside intervals*, the size of the intervals should not matter. Also, by construction, we expect to look up the same number of keys (i.e. edge source identifier) per partition regardless of the vertex interval that it spans. The worst-case complexity (i.e. log(n) comparisons) is always hit for specific partitions (e.g., the last partition) and that this is causing the imbalance but  still don’t this should not have an impact.

We think there could another reason for the imbalance which follows the intuition about vertex interval sizes. There is a 100x difference between the largest and the smallest. This is definitely bound to be a problem for reading in and writing out vertex state. We strongly suspect that the “other barrier time” is actually the writing out of vertex state (it’s a function called state_store) as this time + the gather barrier time is roughly equal to the scatter barrier time (where, leaving aside other possible explanations, the only possible cause of imbalance left is reading in vertex state).

**Solutions:** 

1. trying to make the partition search faster will definitively improve the barrier time but we will still have some unbalancing between machines (due to unbalancing during gather phase and due to different super_partition search times (this will still be present even with a very fast algorithm but less accentuated)).

2. We also should take a closer look about what might cause the "other" barrier time (*), as this time does not appear in the old scheme.

3. The case when we have 32 partitions faster might also be explained by the unbalanced vertex sets as we might get them more balanced when we have 32 partitions than when we have 8.