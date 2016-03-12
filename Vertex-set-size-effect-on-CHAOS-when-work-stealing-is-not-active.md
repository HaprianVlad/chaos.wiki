This section explores the effect of changing the vertex set size when work stealing is not enabled. This time smaller partitions are more advantageous beacause small vertex and edge sets could entirely fit in the memory. Because work stealing is not enabled we expect that smaller partitions will create a more balanced work load for each node. Big partitions take more advantage of data sequentiality when reading the edge set from the secondary storage.

### Experiment
We use a graph RMAT-28 (maximum size of a partition will be 256MB). For partitions of size 512MB and 1024MB we use RMAT-29 and RMAT-30. The memory size allocated for the buffers is 8GB per node and our cluster has 8 nodes. Results of this experiment can be found on the following link:

* https://github.com/HaprianVlad/chaos/blob/trials/trials/results/workStealingOFF/barrierTimeRMAT28.jpg (image 1 barrier time)
* https://github.com/HaprianVlad/chaos/blob/trials/trials/results/workStealingOFF/runnningTimeRMAT28.jpg (image 2 running time)
* https://github.com/HaprianVlad/chaos/blob/trials/trials/results/workStealingOFF/wallTimeRMAT28.jpg (image 3 wall time)
* https://github.com/HaprianVlad/chaos/blob/trials/trials/results/workStealingOFF/resultsWorkStealingOFF.ods (detailed file)

### Observations
The experiment confirms our intuition that, in the absence of work stealing, smaller partitions provide better load balancing (image 1): we can notice that the barrier waiting time increases with the size of the vertex set. Still the sequentiality property when accessing the storage plays a key role. When taking a look at running times we notice that the value set by the autotuner 256MB is the optimal one (image 2 and 3). Smaller partitions have a higher running time in both algorithms due to the lack of sequentiality.

