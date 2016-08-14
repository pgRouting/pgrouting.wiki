##Brief Description

Graph Contraction, when talking about big graphs, like the road graphs, or electric networks, can be used to speed up, some graph algorithms.

The contraction level and contraction operations can become very complex, as the complexity of the graphs grows.
In this implementation, we are making our contraction algorithm simple as possible so that more contraction operations can be added in the future.

In this project two contraction operations are implemented namely:
 - Dead end contraction
 - Linear contraction

##State of the project before GSoC
Previously there is no contraction functionality in the library.

##Implementation
I successfully implemented the following during the summer
 - A framework which supports the addition of new contraction algorithms.
 - Implementation of Dead end contraction.
 - Implementation of Linear contraction which will be used to refine the framework.
 - Additional characteristics where:
   - The user can forbid to contract a particular set of nodes or edges.
   - The user can decide how many times the cycle can be done.
   - The user can decide the order of the operations on a cycle.
 - Proper documentation and tests for the above ­mentioned components.

##Links
 - Below is the link to the branch containing the code

    https://github.com/pgRouting/pgrouting/tree/gsoc-ch

 - Below is the link to the documentation 

    http://docs.pgrouting.org/pre-dev/en/src/contraction/doc/contraction.html

 - Below is the link to all my commits
  
   https://github.com/pgRouting/pgrouting/commits/gsoc-ch?author=sankepallyrohithreddy
 
- Below is the link to all my pull requests

    https://github.com/pgRouting/pgrouting/pulls?q=is%3Apr+author%3Asankepallyrohithreddy+is%3Aclosed4

My work is part of the 2.3.0 release of pgrouting. (programmed for september)

If you want to test my code, you can build the library for yourself following the guidelines here: http://docs.pgrouting.org/dev/en/doc/src/installation/build.html