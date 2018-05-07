PgRouting wiki page for MST and Mincut

# **Contents of the Wiki**
* [Brief Description](https://github.com/pgRouting/pgrouting/wiki/GSOC-2018-MST-AND-MINCUT#brief-description)
* [State of the project before GSOC](https://github.com/pgRouting/pgrouting/wiki/GSOC-2018-MST-AND-MINCUT#state-of-the-project-before-gsoc)
* [Project](https://github.com/pgRouting/pgrouting/wiki/GSOC-2018-MST-AND-MINCUT#project)
* [Log of Pull Requests](https://github.com/pgRouting/pgrouting/wiki/GSOC-2018-MST-AND-MINCUT#log-of-pull-requests)
* [Biography](https://github.com/pgRouting/pgrouting/wiki/GSOC-2018-MST-AND-MINCUT#biography)
* Weekly Report
* [Community Bonding Period](https://github.com/pgRouting/pgrouting/wiki/GSOC-2018-MST-AND-MINCUT#community-bonding-period)
* [Pre-Bonding Period](https://github.com/pgRouting/pgrouting/wiki/GSOC-2018-MST-AND-MINCUT#pre-bonding-period)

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

# **Log of Pull Requests**
  | Pull Request | Description | Date | Status |
  --- | --- | --- | ---
  [#997](https://github.com/pgRouting/pgrouting/pull/997) | Doxygen documentation of get_check_data | 3 Feb 2018 | Merged
  [#975](https://github.com/pgRouting/pgrouting/pull/975) | Improve code of Class Pgr_allpairs | 15 Dec 2017 | Merged

# **Biography**
* Name    : Aditya Pratap Singh 
* Country : India
* School  : [IIT Bhubaneswar](http://www.iitbbs.ac.in/)
    * Degree : B.Tech in Electronics & Communication Engineering
* Email   : adityapratap.singh28@gmail.com 

# **Community Bonding Period**
  - [x] Set up Wiki Page
  - [x] Hand-Written copy of OSGeo mail ([Issue #6](https://github.com/apslight/pgrouting/issues/6))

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