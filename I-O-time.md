In the old version of chaos, the edge sets of each partition were distributed over all the disks in order to obtain better disk load balancing and usage. This was needed because edge sets were very different so if we stripe edges when one of the machines will finish its partition, the disk throughput for the other machines will increase (if work stealing is off) or multiple machines working on same partition will not be blocked by accessing a single disk (if work stealing is on). This can be confirmed by more or less same I/O time (570s for pagerank on RMAT28) for both cases.

In the case when we partition for same edge set + vertex set size, the load unbalance between machines is much reduced. Thus stripping edges between machines might increase the I/O time, by loosing the advantage of big sequential access on the edge set. In this case, during the scatter phase, the disk will get the same number of requests in both cases(so we are less likely to be in a case when two or more disks answer to the same machine) (edges local or edges striped), so stripping them will just create more seek for a disk in order to give the correspondent partition stripes for each of its clients. This holds for the scatter phase where the disk accesses are balanced. This translates in an increase of I/O time (700s). We try to deactivate the edge stripping and run the experiment again. Depending on the algorithm we might get big imbalance between updates, so stripping edges trough disks might again be useful(as one machine might finish writing updates faster than the others so the others might benefit from its disk throughput).

Results for the new version (the one were edges are local):

PAGERANK

1. Increased write time and slightly decreased read time.

2. Decreased I/O time.

3. Same I/O wait time.

4. Faster gather and slower scatter.

5. Very small unbalancing (this is good)

BFS: 

The main problem now remains I/O... (total running time when edges are not striped is around 100 s bigger, even load balance is good...) 

We notice that the problem when edges are local is the fact that updates need to be written on remote machines so the write time increases due to the fact that when edges are local batch IO is off. Thus we try to stripe the updates and read/write them using batch IO.


We run PAGERANK and BFS on RMAT28. In both cases we achieved a very good load  balancing between machines for scatter+gather phases. However the total running time didn't decrease in comparison with the version were edges are striped. 

For pagerank

The main reason about this is that when edges are local, updates need to be written locally on different machines and this translates in a bad utilisation of disks (around 150s increased write time, and 100s slower scatter, but faster gather). Thus we changed the code such that edges are local but updates are stripped. This solved the problem of write time (scatter is faster with 100s) but increased the read time and gather is slower with 100s. So it seems that having edges locally is very good for the gather phase (the gather phase is around 100s faster in the case where edges and updates are written locally than the case when either edges or updates are stripped). On the other hand having edges stripped or only updates stripped improves with 100s the scatter phase. 