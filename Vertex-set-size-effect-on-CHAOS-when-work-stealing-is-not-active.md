This section explores the effect of changing the vertex set size when work stealing is not enabled. This time smaller partitions are more advantageous when writing updates, because the updates can be kept in memory and streamed to the disk only once at the end of the scatter phase. Another advantage is that small vertex and edge sets could entirely fit in the memory. Big partitions take more advantage of data sequentiality when reading the edge set from the secondary storage.
### Experiment 1
We run use a graph RMAT-28 (maximum size of a partition will be 256MB). The memory size allocated for the buffers is 8GB. 

[[https://github.com/HaprianVlad/chaos/tree/trials/results/results.jpg | alt=results]