# Overview
Joint inference uses the Cyclades algorithm, which is an algorithm for parallel stochastic optimization. Cyclades maintains serializability (avoids conflicting read/writes to the parameters in a multicore setting) so optimizing with 8 threads produces the same result as optimizing with 1 thread. Serializability is important as conflicts may lead to non-convergence or poorer results.

# Terms


# Main Idea
Cyclades is a partitioning algorithm that creates a schedule of non-conflicting stochastic updates. 

![Cyclades algorithm](https://camo.githubusercontent.com/c22a357519078b301d57b466167ccc6db1194e35/68747470733a2f2f7261772e6769746875622e636f6d2f61676e75736d6178696d75732f6379636c616465732f6d61737465722f696d616765732f4379636c616465732e706e67)

