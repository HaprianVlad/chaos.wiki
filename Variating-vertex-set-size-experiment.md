
The goal of this part is to monitor the running time of CHAOS depending on the size of the vertex set we store in memory, which we will call the size of a partition.

We use a cluster of 8 machines, each having 128GB RAM. We block 120GB of RAM and we use the remaining RAM for store the vertices of each partition (4 GB) and the rest of 4GB for buffers.  
We generated a graph RMAT-30, which has $2^{30}$ nodes and $2^{34}$ edges. The total size of the vertex set is  $2^{30} * 8 = 8 GB$. 
Because the vertex set of each partition has the same size, the maximum size of a partition is 1024 MB. We run two algorithms: BFS and Pagerank for partition sizes in the set :16, 32, 64, 128, 256, 512, 1024 (numbers are in MB). 