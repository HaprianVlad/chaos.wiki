In the old version of chaos, the edge sets of each partition were distributed over all the disks in order to obtain better disk load balancing and usage. This was needed because edge sets were very different so if we stripe edges when one of the machines will finish its partition, the disk throughput for the other machines will increase (if work stealing is off) or multiple machines working on same partition will not be blocked by accessing a single disk (if work stealing is on). This can be confirmed by more or less same I/O time (570s for pagerank on RMAT28) for both cases.

In the case when we partition for same edge set + vertex set size, the load unbalance between machines is much reduced. Thus stripping edges between machines might increase the I/O time, by loosing the advantage of big sequential access on the edge set. In this case, during the scatter phase, the disk will get the same number of requests in both cases(so we are less likely to be in a case when two or more disks answer to the same machine) (edges local or edges striped), so stripping them will just create more seek for a disk in order to give the correspondent partition stripes for each of its clients. This holds for the scatter phase where the disk accesses are balanced. This translates in an increase of I/O time (700s). We try to deactivate the edge stripping and run the experiment again. Depending on the algorithm we might get big imbalance between updates, so stripping edges trough disks might again be useful(as one machine might finish writing updates faster than the others so the others might benefit from its disk throughput).

New version:

PAGERANK

1. Incresased write time and slighly decreased read time.

2. Decreased I/O time.

3. Same I/O wait time.

4. Faster gather and slower scatter.

5. Very small unbalancing (this is good)

BFS: things are a little bit in the reverse way. but still a very good load balance.

Think about things that change between BFS and Pagerank...

The main problem now remains I/O... (total running time when edges are not striped is around 100 s bigger, even load balance is good...) 