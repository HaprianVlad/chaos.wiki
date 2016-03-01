This section explores the effect of changing the vertex set size when work stealing is not enabled. This time smaller partitions are more advantageous when writing updates, because the updates can be kept in memory and streamed to the disk only once at the end of the scatter phase. Another advantage is that small vertex and edge sets could entirely fit in the memory. Big partitions take more advantage of data sequentiality when reading the edge set from the secondary storage.
### Experiment 1
We run use a graph RMAT-28 (maximum size of a partition will be 256MB). The memory size allocated for the buffers is 8GB. Results of this experiment can be found on the following link:

https://github.com/HaprianVlad/chaos/tree/trials/results/results.jpg

As pagerank generates updates at each node, smaller partitions should make more difference in this case because we have to deal with a bigger number of updates (caching them would help more than in the case of BFS). This intuition is confirmed by he slightly accentuated slope for pagerank running time compared to the BFS case.

### Experiment 2
We run use a graph RMAT-30 (maximum size of a partition will be 1024MB). The memory size allocated for the buffers is 8GB.