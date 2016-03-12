CHAOS partitions have the property that the vertex set sizes of each partition are the same. During work stealing the entire vertex set needs to be copied by the stealer in its memory. This suggest that smaller vertex sets, so smaller partitions, will speed up the work stealing. On the other hand having a small partition will not allow us to benefit from the sequential access to edges, so in order to take advantage of the fact that the edge lists can be streamed into the memory, large partitions are desired.

The goal of this experiment is to monitor the running time of CHAOS depending on the size of the vertex set we store in memory, which we will call the size of a partition.

## **Experiment**
We use a cluster of 8 machines, each having 128GB RAM. We block 118GB of RAM and we use the remaining RAM for store the vertices of each partition (2 GB) and the rest of 8GB for buffers.  

We generated a graph RMAT-28, which has 2^28 nodes and 2^32 edges. The total size of the vertex set is  2^28 * 8 = 2 GB. Because the vertex set of each partition has the same size, the maximum size of a partition is 256 MB. We run two algorithms: BFS and Pagerank for partition sizes in the set: 4, 8, 16, 32, 64, 128, 256 MB. The partitions of size 512MB/1024MB and generated with a graph RMAT-29/RMAT-30 and the final running time is divided by 2/4. The results for this experiment are on the following link:
* https://github.com/HaprianVlad/chaos/blob/trials/trials/results/workStealingON/variatingVertexSetWorkStealingON.jpg (image)
* https://github.com/HaprianVlad/chaos/blob/trials/trials/results/workStealingON/resultsWorkStealingON.ods (full data table)

## **Observations**

For both algorithms the minimum running time value is attended when we have partitions where the vertex set is of size 256MB. This corresponds to the minimum number of partitions, such that the vertex set fits in memory and each node has at least one partition. This is exactly what the autotuner tries to achieve. 



