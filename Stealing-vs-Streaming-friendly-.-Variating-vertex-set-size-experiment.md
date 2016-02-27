CHAOS partitions have the property that the vertex set sizes of each partition are the same. During work stealing the entire vertex set needs to be copied by the stealer in its memory. This suggest that smaller vertex sets, so smaller partitions, will speed up the work stealing. On the other hand having a small partition will not allow us to benefit from the sequential access to edges, so in order to take advantage of the fact that the edge lists can be streamed into the memory, large partitions are desired.

The goal of this experiment is to monitor the running time of CHAOS depending on the size of the vertex set we store in memory, which we will call the size of a partition.

## **Experiment 1**
We use a cluster of 8 machines, each having 128GB RAM. We block 120GB of RAM and we use the remaining RAM for store the vertices of each partition (4 GB) and the rest of 4GB for buffers.  

We generated a graph RMAT-30, which has 2^30 nodes and 2^34 edges. The total size of the vertex set is  2^30 * 8 = 8 GB. Because the vertex set of each partition has the same size, the maximum size of a partition is 1024 MB. We run two algorithms: BFS and Pagerank for partition sizes in the set :16, 32, 64, 128, 256, 512, 1024 (numbers are in MB). 

Because the size of memory allocated for the in memory buffers is rather small, the time taken just to partition the graph is rather huge. Obtaining results for the above partition sizes takes even more time.

## **Experiment 2**
We change the graph to RMAT-28 (4 times smaller than the graph from experiment one) and we also increase the memory size allocated for the buffers to 8GB. By the same deduction as before the maximum size of a partition will be 256 MB.
Results: 256MB (8 partitions) - 889 seconds
128MB (16 partitions)
64MB (32 partitions)
32MB (64 partitions)
16MB (128 partitions)


