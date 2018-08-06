PgRouting wiki page for MST and Mincut

# **Contents of the Wiki**
* [Brief Description](https://github.com/pgRouting/pgrouting/wiki/GSOC-2018-MST-AND-MINCUT#brief-description)
* [State of the project before GSOC](https://github.com/pgRouting/pgrouting/wiki/GSOC-2018-MST-AND-MINCUT#state-of-the-project-before-gsoc)
* [Project](https://github.com/pgRouting/pgrouting/wiki/GSOC-2018-MST-AND-MINCUT#project)
* [Log of Pull Requests](https://github.com/pgRouting/pgrouting/wiki/GSOC-2018-MST-AND-MINCUT#log-of-pull-requests)
* [Biography](https://github.com/pgRouting/pgrouting/wiki/GSOC-2018-MST-AND-MINCUT#biography)
* [Weekly Report](https://github.com/pgRouting/pgrouting/wiki/GSoC-2018-MST-and-Mincut#weekly-report)
  * [Final Evaluation Period](https://github.com/pgRouting/pgrouting/wiki/GSoC-2018-MST-and-Mincut#final-evaluation-period)
  * [Second Evaluation Period](https://github.com/pgRouting/pgrouting/wiki/GSoC-2018-MST-and-Mincut#second-evaluation-period)
  * [First Evaluation Period](https://github.com/pgRouting/pgrouting/wiki/GSoC-2018-MST-and-Mincut#first-evaluation-period)
* [Community Bonding Period](https://github.com/pgRouting/pgrouting/wiki/GSOC-2018-MST-AND-MINCUT#community-bonding-period)
  * [Pre-Bonding Period](https://github.com/pgRouting/pgrouting/wiki/GSOC-2018-MST-AND-MINCUT#pre-bonding-period)
  * [Timeline](https://github.com/pgRouting/pgrouting/wiki/GSOC-2018-MST-AND-MINCUT#timeline)
* [References](https://github.com/pgRouting/pgrouting/wiki/GSOC-2018-MST-AND-MINCUT#references)

# **Brief Description**
Graph connectivity is one of the classical subjects in graph theory and has many practical applications. A Minimum Spanning Tree in an undirected connected weighted graph is a spanning tree of minimum weight. For this I will implement two Functions that are Prim Algorithms and Kruskal Algorithms.

Finding the minimum cut of an edge weighted graph is a fundamental algorithmic problem. Stoer–Wagner algorithm is a recursive algorithm to solve the minimum cut problem in undirected weighted graphs with non-negative weights. The essential idea of this algorithm is to shrink the graph by merging the most intensive vertices, until the graph only contains two combined vertex sets. I will implement Min-Cut by Stoer Wagner function.

# **State of the project before GSOC**
Current state of PgRouting do not support Minimum Spanning Tree And MinCut. My project goal is to implement Prim algotithm, Kruskal algorithms and mincut by Stoer Wagner.

# **Project**
  * [Proposal](https://docs.google.com/document/d/1cL71HaaammJY_Hw_rZb5lpkWUg-u-uINasFrDU2TtP4/edit?usp=sharing)
  * Slides
     * [Kruskal's MST](https://docs.google.com/presentation/d/1AegT_Z502fJt2Zj9RfUs7QrjAR-GR25J1J4gxTHzipE/edit#slide=id.g3475b13dfa_0_356)
     * [Prim's MST](https://docs.google.com/presentation/d/1N62Il1MMHPkYjkxsV8pFGHblHNCvHOobIljEWIektFk/edit#slide=id.g314108e333_0_55)
     * [Mincut](https://docs.google.com/presentation/d/1N3ItzKnjSG0RVbgaBLUBMgwIOSzsYCRPdFHX02cg9lo/edit#slide=id.g3141adc0ff_0_444)
  * [Github Branch](https://github.com/pgRouting/pgrouting/tree/gsoc/mincut)
  * [Tag](https://github.com/pgRouting/pgrouting/releases/tag/gsoc2018-apslight-lw)
  * [Final presentation](https://docs.google.com/presentation/d/1g46CsdTEdZLpsAKNOWfI7R6A2QX6_3ycjFf1fUzMri0/edit?usp=sharing)

# **Log of Pull Requests**
  | Pull Request | Description | Date | Status |
  --- | --- | --- | ---
[#1079](https://github.com/pgRouting/pgrouting/pull/1079) | GSoC'18 MST and Mincut | 01 August 2018 | Merged
[#1075](https://github.com/pgRouting/pgrouting/pull/1075) | Compile my work with gcc7 | 31 July 2018 | Merged
[#1071](https://github.com/pgRouting/pgrouting/pull/1071) | [WIP] Implementation of random spanning tree | 29 July 2018 | Merged
[#1069](https://github.com/pgRouting/pgrouting/pull/1069) | [WIP] Basic code for pgr_randomSpanningTree | 22 July 2018 | Merged
[#1063](https://github.com/pgRouting/pgrouting/pull/1063) | Documentation, test, pgTAP for pgr_stoerWagner | 15 July 2018 | Merged
  [#1056](https://github.com/pgRouting/pgrouting/pull/1056) | pgTAP for pgr_kruskal and Implementation of pgr_stoerWagner | 8 July 2018 | Merged
  [#1054](https://github.com/pgRouting/pgrouting/pull/1054) | [WIP]Documentation of pgr_kruskal | 1 July 2018 | Merged
  [#1051](https://github.com/pgRouting/pgrouting/pull/1051) | C++ implementation of pgr_kruskal | 24 June 2018 | Merged
  [#1047](https://github.com/pgRouting/pgrouting/pull/1047) | [WIP] Basic code of pgr_kruskal | 17 June 2018 | Merged
  [#1044](https://github.com/pgRouting/pgrouting/pull/1044) | Implementation of pgr_prim with refined signature | 14 June 2018 | Merged
  [#1041](https://github.com/pgRouting/pgrouting/pull/1041) | [WIP] PgTap Tests for pgr_prim | 10 June 2018 | Merged
  [#1038](https://github.com/pgRouting/pgrouting/pull/1038) | [WIP] Documentation and Implementation of pgr_prim | 3 June 2018 | Merged
  [#1035](https://github.com/pgRouting/pgrouting/pull/1035) | [WIP] Full Implementation of pgr_prim(c/c++) | 27 May 2018 | Merged
  [#1031](https://github.com/pgRouting/pgrouting/pull/1031) | [WIP]Implementation of PRIM Algorithm | 19 May 2018 | Merged 
  [#997](https://github.com/pgRouting/pgrouting/pull/997) | Doxygen documentation of get_check_data | 3 Feb 2018 | Merged
  [#975](https://github.com/pgRouting/pgrouting/pull/975) | Improve code of Class Pgr_allpairs | 15 Dec 2017 | Merged

# **Biography**
* Name    : Aditya Pratap Singh 
* Country : India
* School  : [IIT Bhubaneswar](http://www.iitbbs.ac.in/)
    * Degree : B.Tech in Electronics & Communication Engineering
* Email   : adityapratap.singh28@gmail.com 

# **Weekly Report**

# **Final evaluation period**
## Week 12

Tag: https://github.com/pgRouting/pgrouting/releases/tag/gsoc2018-apslight-lw  
Goole presentation : https://docs.google.com/presentation/d/1g46CsdTEdZLpsAKNOWfI7R6A2QX6_3ycjFf1fUzMri0/edit?usp=sharing

1. **What did you get done this week?** 
      * Compile my project code with gcc7 
      * Make a google presentation of my project.    
    Detailed can be found here [1][2].
 
2. **What am I going to achieve for next week?**  
     Make final report and complete the final evaluation.

3. **Is there any blocking issue?**  
   No, at the moment I’m not blocked.
* The wiki page can be found in [3].
* The repository can be found in [4].

[1] https://github.com/pgRouting/pgrouting/pull/1075

[2] https://github.com/pgRouting/pgrouting/pull/1079

[3] https://github.com/pgRouting/pgrouting/wiki/GSoC-2018-MST-and-Mincut#week-12

[4] https://github.com/pgRouting/pgrouting/tree/gsoc/mincut  

## Week 11
1. **What did you get done this week?** I implemented c++ code of random_Span_Tree [1] and implemented in pgRouting for undirectred graph only. To run this function graph must be connected so I used connectedComponent  function in sql code. Detailed can be found here [2].
 
2. **What am I going to achieve for next week?**
    * I'll clean unused code.
    * Is to make the code compatible with some changes in develop branch.
    * Do small presentation of implemented function.
3. **Is there any blocking issue?**  
   No, at the moment I’m not blocked.
* The wiki page can be found in [3].
* The repository can be found in [4].

[1] https://github.com/apslight/Sample-Code/blob/master/randomSpanningTree/randomSpanTree.cpp

[2] https://github.com/pgRouting/pgrouting/pull/1071 

[3] https://github.com/pgRouting/pgrouting/wiki/GSoC-2018-MST-and-Mincut#week-11

[4] https://github.com/pgRouting/pgrouting/tree/gsoc/mincut  

## Week 10
1. **What did you get done this week?** Read about RandomSpanningTree 
   ### RandomSpanningTree
   The random_spanning_tree() function generates a random spanning tree on a directed or undirected graph. The 
   algorithm used is Wilson's algorithm. There must be a path from every non-root vertex of the graph to the 
   root; the algorithm typically enters an infinite loop when given a graph that does not satisfy this property, 
   but may also throw the exception loop_erased_random_walk_stuck if the search reaches a vertex with no 
   outgoing edges. Both weighted and unweighted versions of random_spanning_tree() are implemented. In the 
   unweighted version, all spanning trees are equally likely. In the weighted version, the probability of a 
   particular spanning tree being selected is the product of its edge weights.

   References:
   * https://en.wikipedia.org/wiki/Loop-erased_random_walk
   * http://staff.utia.cas.cz/swart/present/UST.pdf

   Prepare Basic code of randomSpanningTree(). Detailed can be found here [1].
 
2. **What am I going to achieve for next week?**
    * I'll implement random_spanning_tree() and write documentation.
3. **Is there any blocking issue?**  
   No, at the moment I’m not blocked.
* The wiki page can be found in [2]
* The repository can be found in [3]

[1] https://github.com/pgRouting/pgrouting/pull/1069 

[2] https://github.com/pgRouting/pgrouting/wiki/GSoC-2018-MST-and-Mincut#week-10

[3] https://github.com/pgRouting/pgrouting/tree/gsoc/mincut  

## Week 9
1. **What did you get done this week?** Use connenctedComponent function for pgr_stoerWagner query because it only works on connected graph and create documentation, tests, pgTAP for pgr_stoerWagner. Detailed can be found here [1].
   - [x]  Tests Dir
        * `doc-stoerWagner.result`
        * `doc-stoerWagner.test.sql`
        * `test.conf`
   - [x]   Documentation
        * `doc-pgr_stoerWagner.queries`
        * `pgr_stoerWagner.rst`
   - [x]   pgTAP
        * `compare.test.sql`
        * `stoerWagner-innerQuery.sql`
        * `stoerWagner-types-check.sql`
 
2. **What am I going to achieve for next week?**
    * I'll study about random_spanning_tree( ) and implement basic code.
3. **Is there any blocking issue?**  
   No, at the moment I’m not blocked.
* The wiki page can be found in [2]
* The repository can be found in [3]

[1] https://github.com/pgRouting/pgrouting/pull/1063  

[2] https://github.com/pgRouting/pgrouting/wiki/GSoC-2018-MST-and-Mincut#week-9

[3] https://github.com/pgRouting/pgrouting/tree/gsoc/mincut  

# **Second evaluation period**
## Week 8
1. **What did you get done this week?** Create pgTAP for pgr_kruskal and prepare basic code and implement pgr_stoerWagner. Detailed can be found here [1].

   * PgTap Directory of mst
     - [x] Create `kruskal-innerQuery.sql`
     - [x] Create `kruskal-types-check.sql`
     - [x] Modified `compare.test.sql` 

    Signature of stoerWagner algorithm:
     ```
     seq | edge | cost | mincut 
     ```   
2. **What am I going to achieve for next week?**
    * Refine signature of pgr_stoerWagner and then implement test, pgTAP, documentation.
3. **Is there any blocking issue?**  
   No, at the moment I’m not blocked.
* The wiki page can be found in [2]
* The repository can be found in [3]

[1] https://github.com/pgRouting/pgrouting/pull/1056  

[2] https://github.com/pgRouting/pgrouting/wiki/GSoC-2018-MST-and-Mincut#week-8

[3] https://github.com/pgRouting/pgrouting/tree/gsoc/mincut  

## Week 7
1. **What did you get done this week?** Refine signature and implemented test and documentation of pgr_kruskal and changed prim directory to mst directory. Detailed can be found here [1].

    Refined Signature of kruskal algorithm:
     ```
     seq | component | edge | cost | tree_cost 
     ```
   * Test Directory
     - [x] Create `doc-kruskal.result`
     - [x] Create `doc-kruskal.test.sql`
   * Doc Directory
     - [x] Modified `CMakeLists.txt`
     - [x] Create `doc-pgr_kruskal.queries`
     - [x] Create `pgr_kruskal.rst`   
2. **What am I going to achieve for next week?**
    * Create pgTAP of pgr_kruskal function and then start with min-cut algorithm.
3. **Is there any blocking issue?**  
   No, at the moment I’m not blocked.
* The wiki page can be found in [2]
* The repository can be found in [3]

[1] https://github.com/pgRouting/pgrouting/pull/1054  

[2] https://github.com/pgRouting/pgrouting/wiki/GSoC-2018-MST-and-Mincut#week-7  

[3] https://github.com/pgRouting/pgrouting/tree/gsoc/mincut  

## Week 6
1. **What did you get done this week?** Implemented the kruskal algorithm and then add the connected component to get the minimum spanning tree of each subgraph. Detailed can be found here [1].  
     Current Signature of kruskal algorithm:
     ```
     seq | sub_graph | edge | cost | tree_cost 
     ```
2. **What am I going to achieve for next week?**
    * Refine signature and add test, documentation and pgTAP.
3. **Is there any blocking issue?**  
   No, at the moment I’m not blocked.
* The wiki page can be found in [2]
* The repository can be found in [3]

[1] https://github.com/pgRouting/pgrouting/pull/1051  

[2] https://github.com/pgRouting/pgrouting/wiki/GSoC-2018-MST-and-Mincut#week-6  

[3] https://github.com/pgRouting/pgrouting/tree/gsoc/mincut  

## Week 5
1. **What did you get done this week?** I refined the signature of pgr_prim and add new documentation and it's pgTap [1]. Create basic code of kruskal algorithm [2].
   * Src Directory
     - [x] Create `prim.c` & `prim_driver.cpp`
   * Include Directory
     - [x] Create `prim_driver.h` & `pgr_kruskal.hpp`
   * Sql Directory
     - [x] Create `prim.sql`     
     
2. **What am I going to achieve for next week?**
    * I'll implement pgr_kruskal and if time permit then add documentation. 
3. **Is there any blocking issue?**  
   No, at the moment I’m not blocked.
* The wiki page can be found in [3]
* The repository can be found in [4]

[1] https://github.com/pgRouting/pgrouting/pull/1044
  
[2] https://github.com/pgRouting/pgrouting/pull/1047

[3] https://github.com/pgRouting/pgrouting/wiki/GSoC-2018-MST-and-Mincut#week-5  

[4] https://github.com/pgRouting/pgrouting/tree/gsoc/mincut  

# **First evaluation period**
## Week 4
1. **What did you get done this week?** I added pgTAP for pgr_prim and refining signature, column names and output results. Detailed can be found here [1].
   * pgTAP Directory
     - [x] Create 'compare.test.sql'
     - [x] Create 'prim-innerQuery.sql'
     - [x] Create 'prim-types-check.sql'
   * Refining Signatures  
     Old Signature:
     ```
     seq | prim_tree | start_node | end_node | edge | cost | agg_cost 
     ```
     New Signature:
     ```
     seq | root_vertex | node | edge | cost | agg_cost | tree_cost 
     ```      
2. **What am I going to achieve for next week?**
    * I'll add the functionality of multiple root_vertex and then start with kruskal algorithm.
3. **Is there any blocking issue?**  
   No, at the moment I’m not blocked.
* The wiki page can be found in [2]
* The repository can be found in [3]

[1] https://github.com/pgRouting/pgrouting/pull/1041  

[2] https://github.com/pgRouting/pgrouting/wiki/GSoC-2018-MST-and-Mincut#week-4  

[3] https://github.com/pgRouting/pgrouting/tree/gsoc/mincut  

## Week 3
1. **What did you get done this week?** I uses connected component for disconnected graph to get minimum spanning tree of all sub-graph. I added the functionality of choosing root vertex. Detailed can be found here [1].
   * Include Directory
     - [x] Fix `pgr_prim.hpp`
   * Test Directory
     - [x] Create 'test.conf'
     - [x] Create 'doc-prim.result'
     - [x] Create 'doc-prim.test.sql'
   * Doc Directory
     - [x] Create 'CMakeLists.txt'
     - [x] Create 'doc-pgr_prim.queries'
     - [x] Create 'pgr_prim.rst'   
2. **What am I going to achieve for next week?**
    * Create pgTAP of pgr_prim function and if time permit then start with kruskal algorithm.
3. **Is there any blocking issue?**  
   No, at the moment I’m not blocked.
* The wiki page can be found in [2]
* The repository can be found in [3]

[1] https://github.com/pgRouting/pgrouting/pull/1038  

[2] https://github.com/pgRouting/pgrouting/wiki/GSoC-2018-MST-and-Mincut#week-3  

[3] https://github.com/pgRouting/pgrouting/tree/gsoc/mincut  

## Week 2
1. **What did you get done this week?** Get more familiar with pgRouting architecture and implemented pgr_prim function. I tested with pgRouting sample data and with other data and now it is working. Detailed can be found here [1].
   * Include Directory
     - [x] Create `pgr_prim.hpp`
     - [x] Create `pgr_prim_t.h`
     - [x] Deleted `pgr_primGraph.hpp`
     - [x] Fix `pgr_prim.hpp`  
2. **What am I going to achieve for next week?**
   * Fix some bug of pgr_prim if found
   * Create test, documentation and pgTAP of pgr_prim function.
3. **Is there any blocking issue?**  
   No, at the moment I’m not blocked.
* The wiki page can be found in [2]
* The repository can be found in [3]

[1] https://github.com/pgRouting/pgrouting/pull/1035  

[2] https://github.com/pgRouting/pgrouting/wiki/GSoC-2018-MST-and-Mincut#week-2  

[3] https://github.com/pgRouting/pgrouting/tree/gsoc/mincut  

## Week 1
1. **What did you get done this week?** I generated the initial code for pgr_prim using the template pgr_dijkstra code and fix these files. And detailed can be found here [1].
   * Src Directory
     - [x] Create `CMakeLists.txt` & `prim.c` & `prim_driver.cpp`
   * Include Directory
     - [x] Create `prim_driver.h`
   * Sql Directory
     - [x] Create `CMakeLists.txt` & `prim.sql` 
2. **What am I going to achieve for next week?**
   * Full Implementation of pgr_prim
   * Create `pgr_prim.hpp` & `pgr_prim_t.h`  
3. **Is there any blocking issue?**  
   No, at the moment I’m not blocked.
* The wiki page can be found in [2]
* The repository can be found in [3]

[1] https://github.com/pgRouting/pgrouting/pull/1031

[2] https://github.com/pgRouting/pgrouting/wiki/GSoC-2018-MST-and-Mincut#week-1

[3] https://github.com/pgRouting/pgrouting/tree/gsoc/mincut

# **Community Bonding Period**
  - [x] Set up Wiki Page
  - [x] Edit all info related to your project in OSGeo wiki.
  - [x] Get to know your mentors
  - [x] Introduce yourself and your project in SOC mailing list and your software mailing list
  - [x] Familiarize with the community practices and processes.
  - [x] Hand-Written copy of OSGeo mail ([Issue #6](https://github.com/apslight/pgrouting/issues/6))
  - [x] [Team Work](https://docs.google.com/document/d/1hA43Eq_BNpsl-_ZxSl9wxBZHH7OmUz2Z-nCNa2SDeQs/edit?usp=sharing)
       * Detailed explanation how PostgreSQL is connected to C function.
       * Working of C/C++ Driver    
  - [x] Become familiar with the developer manuals.  
  - [x] [Practice pgTAP](https://github.com/apslight/pgrouting/pull/7) 

# **Pre-Bonding Period**
  * ### **Watch C++ video for better understanding** ([Issue #5](https://github.com/apslight/pgrouting/issues/5))
     - [x] https://www.youtube.com/watch?v=eidEEmGLQcU 
     - [x] https://www.youtube.com/watch?v=u5senBJUkPc
     - [x] https://www.youtube.com/watch?v=YnWhqhNdYyk
     - [x] https://www.youtube.com/watch?v=1OEu9C51K2A
     - [x] https://www.youtube.com/watch?v=xnqTKD8uD64
     - [x] https://www.youtube.com/watch?v=86xWVb4XIyE
     - [x] Make Report
  * ### **Create demo function pgr_naziiDijkstra** ([Issue #4](https://github.com/apslight/pgrouting/issues/4))
     - [x] Edit the create.sh (in tools/template directory) according to need
     - [x] Create file in src, pgtap, sql, doc, include, test of my function
  * ### **Study git branching model & commands** ([Issue #2](https://github.com/apslight/pgrouting/issues/2))
      * Study

          - [x] http://nvie.com/posts/a-successful-git-branching-model/
          - [x] https://git-scm.com/doc
  * ### **Initial Tasks**
     - [x] Fork PgRouting
     - [x] Install Dependencies
     - [x] Build and Compile pgRouting
     - [x] Create account on [Travis](https://travis-ci.org/profile/apslight) and [AppVeyor](https://ci.appveyor.com/projects)  
     - [x] Read [https://summerofcode.withgoogle.com/terms/student](https://summerofcode.withgoogle.com/terms/student)
     - [x] Read [https://wiki.osgeo.org/wiki/Google_Summer_of_Code_Recommendations_for_Students](https://wiki.osgeo.org/wiki/Google_Summer_of_Code_Recommendations_for_Students)
     - [x] Write [Proposal](https://docs.google.com/document/d/1uX6fsw2F0zQ6K1-3q8nxWYEC6Mvt-OI8y7NGdxLQUl4/edit?usp=sharing)

# **Timeline**
  ## Community Bonding Period (April 23 - May 13 )
   + Create a wiki page for TODO tasks and weekly reports.
   + Learn more about fork.
   + Getting familiar with the community, the BGL docs.
   + Get familiar with the PgRouting architecture.
   + Develop a better understanding of postGIS, postgreSQL and PL/pgsql. Get familiar with postgreSQL procedural language.
   + Watch C++ videos for better understanding of C++ and STL.
   + Go through pgTap for creating unit tests for PostgreSQL.

  ## Official Coding Period ( May 14 - August 14 )
   ### Official Coding Period Phase 1 ( May 14 - June 10 )   
***
   * _**Week 1 ( May 14 to May 21 )**_
      + Learn and create initial documentation of implementing functions.
      + Learn more about Boost C++ graph library using in this project.
  
   * _**Week 2 ( May 22 to May 28 )**_
      + Learn how to implement functions for pgRouting by the BGL.
      + Go through boost related work in pgRouting for a better understanding and skills on the implementation.
   
   * _**Week 3 to 4 ( May 29 to June 11 )**_
      + Implement pgr_prim() function.
      + Create documentation and test of pgr_prim() function.
      + Create pgTap unit test for pgr_prim() function.

### First evaluation period (June 11 to June 15, 2018)
   * Mentors evaluate me and I evaluate mentors of officially coding period phase 1.
   * Deliver pgr_prim() function and its documentation, test and pgTap.
*** 

   ### Official Coding Period Phase 2 (June 11 to July 8, 2018 )
***
   * _**Week 5 to 7 ( June 11 to July 1 )**_
     + Work on the feedback as provided after the first evaluation.
     + Implement pgr_kruskal() function.
     + Create documentation and test of pgr_kruskal() function.
     + Create pgTap unit test for pgr_kruskal() function.

   * _**Week 8 ( July 2 to July 8 )**_
     + Implement pgr_stoerWagnerMinCut().

   ### Second evaluation period ( July 9 to July 13, 2018 )
   * Mentors evaluate me and I evaluate the mentors of coding period phase 2.
   * Deliver pgr_kruskal function and its documentation, test, pgTap and pgr_stoerWagnerMinCut() functions.
***

   ### Official Coding Period Phase 3 ( July 9 to August 5, 2018 )
***
   * _**Week 9 to 10 ( July 9 to July 23 )**_
     + Work on the feedback as provided after the second evaluation.
     + Create documentation of pgr_stoerWagnerMinCut() function.
     + Create test for the pgr_stoerWagnerMinCut() function.
     + Create pgTAp for the pgr_stoerWagnerMinCut() function.

   * _**Week 11 to 12 ( July 24 to August 5 )**_
     + Work on the final submission report.
     + Rigorous bug fixes and improve documentation. 
     + Prepare for the final delivery.

   ### Final evaluation period ( August 6 to August 14, 2018 )
   * Wrap up the project and submit final evaluation of my mentors of Coding Period Phase 3.
   * Deliver pgr_stoerWagnerMinCut() documentation, test, pgTap.
***
# **References**
1. ICS 161: Design and Analysis of Algorithms Lecture notes for February 6, 1996 https://www.ics.uci.edu/~eppstein/161/960206.html
2. Mechtild Stoer and Frank Wagner, [A Simple Min Cut Algorithm](http://www.diss.fu-berlin.de/docs/servlets/MCRFileNodeServlet/FUDOCS_derivate_000000000270/1994_12.pdf) 
3. [Minimum Spanning Trees and Prim's Algorithm](https://home.cse.ust.hk/~dekai/271/notes/L07/L07.pdf) 
4. https://algs4.cs.princeton.edu/43mst/
5. Minimum Spanning Tree, https://www.scribd.com/presentation/368401579/19PrimKruskal-ppt
6. Min_cut, www.cse.iitd.ernet.in/~naveen/courses/CSL758/mfmc.ppt

