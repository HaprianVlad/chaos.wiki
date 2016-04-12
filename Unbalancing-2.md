We conclude that the main causes of our load unbalance are:

1.
Due to very different vertex sets the state load and state store take very different times on different machines (the last one has barrier time 0 as it has the biggest vertex set).

I would suggest to try to optimize the case of one partition per machine by having the vertex state loaded only once at the beginning and stored at the end of the algorithm and not after each scatter-gather phase. This should turn in a decrease of the state load/store barrier time. Notice that implementing this will make a huge mess if we try to activate work stealing, but one thing at the time.

Results of this optimization: As expected the barrier times for state load and state store almost vanish. Notice that even this is a good optimization, the case when we have only one partition per machine in the new partitioning scheme does not happen very often (because the vertex sets of last partitions are very big they might overflow the ram, so more partitions need to be created).


2.
While each scatter the map_offset function is called which implies a super_partition binary search. Because the number of edges on each machine is the same this function is not called a different number of times on different machines. In this case the unbalance comes from the fact that some machines (ex machine 4) finds its super_partitions 3 times faster than others (ex machine 7). This can be also observed as a big barrier time for machine 4 (as it finishes faster).

The solution here would be to cache the super_partition id for each scatter phase (as the super partition does not change while scatter), such that map_offset will occur big cost only once per scatter phase and not at each vertex. The average barrier time for scatter is the following: 11.65s(no cache), 9.35s (with cache). Not a huge decrease..

Strange things:

 for 32 partitions scatter time and scatter barrier time is less than for 8 partitions.