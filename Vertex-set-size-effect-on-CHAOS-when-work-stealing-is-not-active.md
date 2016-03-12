This section explores the effect of changing the vertex set size when work stealing is not enabled. This time smaller partitions are more advantageous when writing updates, because the updates can be kept in memory and streamed to the disk only once at the end of the scatter phase. Another advantage is that small vertex and edge sets could entirely fit in the memory. Because work stealing is not enabled we expect that smaller partitions will create a more balanced work load for each node. Big partitions take more advantage of data sequentiality when reading the edge set from the secondary storage.

### Experiment
We use a graph RMAT-28 (maximum size of a partition will be 256MB). For partitions of size 512MB and 1024MB we use RMAT-29 and RMAT-30. The memory size allocated for the buffers is 8GB per node and our cluster has 8 nodes. Results of this experiment can be found on the following link:

* https://github.com/HaprianVlad/chaos/blob/trials/trials/results/workStealingOFF/runnningTimeRMAT28.jpg (image running time)
* https://github.com/HaprianVlad/chaos/blob/trials/trials/results/workStealingOFF/wallTimeRMAT28.jpg (image wall time)
* https://github.com/HaprianVlad/chaos/blob/trials/trials/results/workStealingOFF/resultsWorkStealingOFF.ods (detailed file)

### Observations
The experiment confirms our intuition that, in the absence of work stealing, smaller partitions provide better running time: the 3 advantages listed in the beginning compensate the multiple swaps between partitions translated in disk waiting time.

As Pagerank generates updates at each node, smaller partitions should make more difference in this case because we have to deal with a bigger number of updates (caching them would help more than in the case of BFS). This intuition is confirmed by the slightly accentuated slope for Pagerank running time compared to the BFS case.

On the other hand to small partitions make us creating too many swaps and loose the sequentiality of the data. The following image confirms this hypothesis:
* https://github.com/HaprianVlad/chaos/blob/trials/trials/results/variatingVertexSetNoWorkStealingPR.jpg (image)


