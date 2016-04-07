In order to confirm our intuitions we do the following experiments:

**1.**
Run pagerank on an undirected graph. This should produce the same number of updates for each partition. Because partitions have same number of edges the unbalancing phenomenon (big barrier times) should disappear. 

Average barrier time: 450s(pagerank directed old partitions), 95.76s (pagerank directed), 100 s (pagerank undirected). ( This proves the contrary of what we expected.)

Notice that running time are not important here as the 2 graphs have different number of edges, but we indeed observe that the time taken by the undirected version is 2 times higher which is as expected.

**2.**
We mesure the scatter gather time and barrier time and compare with the old version of CHAOS by running pagerank on rmat28 with 8 partitions. We expect to see an increase of barrier time for the gather phase in the new version and a decrease in the scatter phase (as the new partitioning mode implies balanced partitions during scatter).

Results: 634.8s/(scatter time new/old), 351.7s/(gather time new/old), 49.27s/(scatter barrier time new/old), 7.03s/(gather barrier time new/old), 2s/(init barrier time new/old), 0.1s/(shut_down barrier time new/old), 36.75s/(other barrier time new/old)



**3.**
We activate the work stealing during gather phase (if too difficult to implement we might take in account using old partitions during gather with work stealing on) 

Questions:

1. Why first gather and then scatter?

2. what could be the impact of vertex stripping?