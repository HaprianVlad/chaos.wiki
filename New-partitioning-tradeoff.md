The new partitioning trade-off consists in creating partitions of same alpha * edge-set + (1- alpha) *vertex-set size. This will create better balanced vertex sets and worse balanced edge sets.

We run pagerank on RMAT28 with 1 partition per machine and optimized state-store and state-load (state load is done only once at the beginning and state store only once at the end).
## Exeriment 1: alpha = 1 

**1. Scatter phase:**

a) average barrier time: 9.92  s 

b) total time: 609  s 

**2. Gather phase:**

a) average barrier time: 1.74  s 

b) total time: 247 s 

**3. Total time:** 980  s 

## Exeriment 2: alpha = 0.5

Results:

**1. Scatter phase:**

a) average barrier time: 20.87s 

For the trade-off version the last machine has the biggest barrier time (75 s) and this is because the edge set of the last partition is the smallest one. For the normal version the barrier time is much less oscillating between machines.

b) total time: 566

Notice that scatter is faster in the trade-off version. This is a the reverse of what I would have expected.

**2. Gather phase:**

a) average barrier time: 3.91 

b) total time: 243.87

**3. Total time:** 920 

## Exeriment 3: alpha = 0.4

Results:

**1. Scatter phase:**

a) average barrier time: 27.75  s 

b) total time: 570  s 

**2. Gather phase:**

a) average barrier time: 3.64  s 

b) total time: 240 s 

**3. Total time:** 918  s 

## Exeriment 4: alpha = 0.3

Results:

**1. Scatter phase:**

a) average barrier time: 54.20 s 

b) total time: 565  s 

**2. Gather phase:**

a) average barrier time: 9.27 s 

b) total time: 242 s 

**3. Total time:** 914  s 


## Exeriment 5: alpha = 0.2

Results:

**1. Scatter phase:**

a) average barrier time: 54.37 s 

b) total time: 561  s 

**2. Gather phase:**

a) average barrier time: 11.125 s 

b) total time: 231 s 

**3. Total time:** 898  s 

## Exeriment 6: alpha = 0.1

Results:

**1. Scatter phase:**

a) average barrier time: 103.125 s 

b) total time: 553  s 

**2. Gather phase:**

a) average barrier time: 17.87 s 

b) total time: 240 s 

**3. Total time:** 897  s 

