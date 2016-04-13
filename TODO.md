1. Fix the hack to determine the last phase in order to do the state store !!!

2. Equal-sum-of-vertices-and-edges partitioning tradeoff (think about multiple constraints variations to obtain different tradeoffs). Notice that here if we don't use min constraints we will get balanced edge-sets for the first partitions and balanced vertex sets for the last partitions in the case of RMAT graphs.This might imply that we get a number of partitions which is not divisible by the number of machines (as only for the last partitions we start to split them due to too big vertex set), so lower degree of parallelism. Thus we need to think about having some min constraints on the vertex sets (my intuition is that this is hard to achieve for general graphs).

3. Size of an edge is 12 bytes !!!

 Dont forget to remove barriers for state load and state store for benchmarks