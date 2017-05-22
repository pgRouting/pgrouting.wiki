# Table of Contents
 * [Brief Description](#brief-description)
 * [State of the project before GSoC](#state-of-the-project-before-gsoc)
 * [Proposal](#proposal)
 * [Slides](#slides)
 * [Branch](#branch)
 * [Reports](#reports)
     * [Week 12](#week-12)
     * [Week 11](#week-11)
     * [Week 10](#week-10)
     * [Week 9](#week-9)
     * [Week 8](#week-8)
     * [Week 7](#week-7)
     * [Week 6](#week-6)
     * [Week 5](#week-5)
     * [Week 4](#week-4)
     * [Week 3](#week-3)
     * [Week 2](#week-2)
     * [Week 1](#week-1)
     * [Bonding](#Bonding)
     * [Pre Bonding](#Pre-Bonding)
 * [References](#references)

# Brief Description

Connected components algorithms are used to analyze graph and solve problems (like 2-satisfiability problem). There are three parts of connected components algorithms in the Boost Graph Library (BGL), 

 - Connected components algorithm. A connected component of an undirected graph is a set of vertices that all reachable from each other.
 - Strongly connected components algorithm. A strongly connected components of an directed graph is a set of vertices that all reachable from each other.
 - Biconnected components algorithm. The biconnected components of a graph are the maximal subsets of vertices such that removal of a vertex from a particular component will not disconnect the component.

This project aims to add those functionalities to pgRouting.

# State of the project before GSoC

Previously there is no contraction functionality in the library.

# Proposal

[Project proposal](xjtumg.me/2017/04/Final-GSoC-Proposal-Submitted/)

# Slides

 - [Connected components](https://docs.google.com/presentation/d/1MVKQR8DkmqhwaP57WSFStvU_kGuYzVUUcJPrhPjNRqg/present#slide=id.g1ee22e81a9_0_58)
 - [Strongly connected components](https://docs.google.com/presentation/d/1lbhAmmRm-a3IAZ3VahQOsA6SaH29ddOnFsoNTOHkGcE/present#slide=id.p)
 - [Biconnected components](https://docs.google.com/presentation/d/1XjL5RvCXbLozcczPv6_laEmjLx6xFGi1kWQQ_q-bXTo/present?slide=id.p)

# Branch

[https://github.com/pgRouting/pgrouting/tree/gsoc/connectComponent](https://github.com/pgRouting/pgrouting/tree/gsoc/connectComponent)

# Reports

 ## Week 12

 ## Week 11

 ## Week 10

 ## Week 9

 ## Week 8

 ## Week 7

 ## Week 6

 ## Week 5

 ## Week 4

 ## Week 3

 ## Week 2

 ## Week 1

 ## Bonding

**Watch videos about C++:**

(Suppose you finish watching this video)

- [x]  https://www.youtube.com/watch?v=u5senBJUkPc


 Task                                                                                         |  Status
 ---------------------------------------------------------------------------------------------|----------
 Get familiar with C++ [Issue](https://github.com/xjtumg/pgrouting/issues/1)                  |  DOING
 GSoC practice linting [Issue](https://github.com/XJTUmg/pgrouting/issues/8)                  |  DONE
 Set up my wiki page [Issue](https://github.com/XJTUmg/pgrouting/issues/7)                    |  DONE
 Practice teamwork [PR](https://github.com/cvvergara/pgrouting/pull/137)                      |  DONE

 ## Pre Bonding

**Watch videos about C++:**

- [x]    https://www.youtube.com/watch?v=eidEEmGLQcU

**Initial tasks**

- [x]    Install Ubuntu 16.04.2 LTS Desktop
- [x]    Dependencies Installation
- [x]    Compiling pgRouting
- [x]    Create an account on Travis and on AppVeyor
- [x]    Be familiar with git
- [x]    Read carefully pgRouting Developer's Documentation
- [x]    Read carefully https://summerofcode.withgoogle.com/terms/student
- [x]        Write a proposal
- [x]        Click “I agree to this Participant Agreement”
- [x]    Read carefully http://write.flossmanuals.net/gsocstudentguide/what-is-google-summer-of-code/
- [x]    Read carefully https://wiki.osgeo.org/wiki/Google_Summer_of_Code_Recommendations_for_Students


 Task                                                                                         |  Status
 ---------------------------------------------------------------------------------------------|----------
 Get familiar with pgRouting on Github [Issue](https://github.com/xjtumg/pgrouting/issues/2)  |  DONE
 Proposal [Issue](https://github.com/xjtumg/pgrouting/issues/3)                               |  DONE
 Fix Warning [Issue](https://github.com/XJTUmg/pgrouting/issues/4)                            |  DONE
 Study git branching model & commands [Issue](https://github.com/XJTUmg/pgrouting/issues/5)   |  DONE
 Improve Proposal [Issue](https://github.com/XJTUmg/pgrouting/issues/6)                       |  DONE

# References
 
 1. "Boost Graph Library: Connected Components - 1.46.0", http://www.boost.org/doc/libs/1_46_0/libs/graph/doc/connected_components.html

 2. "Boost Graph Library: Strongly Connected Components - 1.46.0", http://www.boost.org/doc/libs/1_46_0/libs/graph/doc/strong_components.html

 3. "Boost Graph Library: Biconnected Components and Articulation Points - 1.46.0", http://www.boost.org/doc/libs/1_46_0/libs/graph/doc/biconnected_components.html

 4. "Boost Graph Library: Incremental Connected Components - 1.46.0", http://www.boost.org/doc/libs/1_46_0/libs/graph/doc/incremental_components.html

 5. "Tarjan's strongly connected components algorithm - Wikipedia", https://en.wikipedia.org/wiki/Tarjan%27s_strongly_connected_components_algorithm

 6. "Disjoint sets - Wikipedia", https://en.wikipedia.org/wiki/Disjoint_sets

### link

PUT ALL THE VIDEO LINKS HERE