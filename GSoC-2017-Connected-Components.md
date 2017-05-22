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
     * [Bonding](#bonding)
     * [Pre Bonding](#pre-bonding)
         * [Get familiar with C++](#get-familiar-with-c++)
         * [Improve proposal](#improve-proposal)
         * [Study git branching model & commands](#study-git-branching-model--commands)
         * [Fix warning](#fix-warning)
         * [Get familiar with pgRouting on Github](#get-familiar-with-pgrouting-on-github)
         * [Initial tasks](#initial-tasks)
 * [References](#references)

# Brief Description

Connected components algorithms are used to analyze graph and solve problems (like 2-satisfiability problem). There are three parts of connected components algorithms in the Boost Graph Library (BGL), 

 - Connected components algorithm. A connected component of an undirected graph is a set of vertices that all reachable from each other.
 - Strongly connected components algorithm. A strongly connected components of an directed graph is a set of vertices that all reachable from each other.
 - Biconnected components algorithm. The biconnected components of a graph are the maximal subsets of vertices such that removal of a vertex from a particular component will not disconnect the component.

This project aims to add those functionalities to pgRouting.

# State of the project before GSoC

Previously there is no functionality which analyzes connected components in the library.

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

 Task                                                                                         |  Status
 ---------------------------------------------------------------------------------------------|----------
 Get familiar with C++ [Issue](https://github.com/xjtumg/pgrouting/issues/1)                  |  DOING
 GSoC practice linting [Issue](https://github.com/XJTUmg/pgrouting/issues/8)                  |  DONE
 Set up my wiki page [Issue](https://github.com/XJTUmg/pgrouting/issues/7)                    |  DONE
 Practice teamwork [PR](https://github.com/cvvergara/pgrouting/pull/137)                      |  DONE

 ## Pre Bonding

  ### Get familiar with C++
   
   Watch videos about C++:

   - [x] [https://www.youtube.com/watch?v=eidEEmGLQcU](https://www.youtube.com/watch?v=eidEEmGLQcU)

  ### Improve proposal

   - [x] write and commit sample sql code for demo slides to repo "ExampleCode".
   - [x] find more applications of connected components algorithms.
   - [x] reconsider timeline, try to make it better.
   - [x] complete references.
   - [x] recheck code.
   - [x] format text with a standard font size.
   - [x] remove references, add footnotes.
   - [x] remove 'link', add link to the text.
   - [x] enhance timeline to reflect <a target="_blank" href="https://www.google.com/url?q=https://lists.osgeo.org/pipermail/soc/2017-March/003556.html&sa=D&ust=1490333573218000&usg=AFQjCNEpCTJJJwn-3QyIsmkN0yl3YGmJKA"> these </a> needs.
   - [x] fix a link error in 'Benefits to Community' ('Read more')
   - [x] fix grammer mistakes.
   - [x] add ```cost``` and ```reverse_cost``` parameters to those three proposed functions.
   - [x] add new reference (<a target="_blank" href="http://docs.pgrouting.org/2.4/en/sampledata.html"> pgRouting sample data </a>)
   - [x] investigate ```pgr_labelGraph```. If it can be replaced with one of those three proposed functions, write about it in proposal.
   - [x] add a new line to 'Attention' which has descriptions of the proposed sql queries. (use <a target="_blank" href="http://docs.pgrouting.org/2.4/en/pgRouting-concepts.html#inner-queries"> dijkstra like inner queries </a>).
   - [x] analyze pgRouting Sample Data.

  ### Study git branching model & commands

   links to study:

   - [x] [http://nvie.com/posts/a-successful-git-branching-model/](http://nvie.com/posts/a-successful-git-branching-model/)
   - [x] [https://git-scm.com/doc](https://git-scm.com/doc)


  ### Fix warning

   **for loops to range loops(dont forget the &)**
   - [x] https://github.com/pgRouting/pgrouting/blob/develop/src/trsp/src/GraphDefinition.cpp#L116
   - [x] https://github.com/pgRouting/pgrouting/blob/develop/src/trsp/src/GraphDefinition.cpp#L160
   - [x] https://github.com/pgRouting/pgrouting/blob/develop/src/trsp/src/GraphDefinition.cpp#L317
   - [x] https://github.com/pgRouting/pgrouting/blob/develop/src/trsp/src/GraphDefinition.cpp#L506
   - [x] https://github.com/pgRouting/pgrouting/blob/develop/src/trsp/src/GraphDefinition.cpp#L600

   **using _auto_**
   - [x] https://github.com/pgRouting/pgrouting/blob/develop/src/trsp/src/GraphDefinition.cpp#L107
   - [x] https://github.com/pgRouting/pgrouting/blob/develop/src/trsp/src/GraphDefinition.cpp#L114
   - [x] https://github.com/pgRouting/pgrouting/blob/develop/src/trsp/src/GraphDefinition.cpp#L119

   **more**
   - [x] https://github.com/pgRouting/pgrouting/blob/develop/src/trsp/src/GraphDefinition.cpp#L135
   - [x] https://github.com/pgRouting/pgrouting/blob/develop/src/trsp/src/GraphDefinition.cpp#L349
   - [x] https://github.com/pgRouting/pgrouting/blob/develop/src/trsp/src/GraphDefinition.cpp#L635

   **example of a commit(with a _meaningful message_)**
   ```
   git commit -a -m 'fixing a for loop to range loop'
   ```
   **meaningful examples**
   ```
    for(ruleIndex = 0; ruleIndex < totalRule; ruleIndex++) 
   	bool flag = true;
   	int total_edge = vecRules[ruleIndex].precedencelist.size();
   ```
   to
   ```
    for (const auto &rule : vecRules ) 
   	bool flag = true;
   	auto total_edge = rule.precedencelist.size();
   ```

  ### Get familiar with pgRouting on Github
   Currently trsp <a target="_blank" href="https://travis-ci.org/pgRouting/pgrouting/jobs/201256181#L799"> compilation</a> has lots of problems:

   - Files that start with **/usr/include/postgresql/9.6/server/** are not pgRouting files so they can not be modified.
   - Files that start with **home/travis/build/pgRouting/pgrouting/** belong to pgRouting and they can be modified.
   - [x] Start on develop branch
   - [x] Choose a compilation warning on a file that belongs to pgRouting
   - [x] Propose a solution to remove the warning
   - [x] Submit a pull request to develop.
 
  ### Initial tasks
   - [x] Install Ubuntu 16.04.2 LTS Desktop
   - [x] Dependencies Installation
   - [x] Compiling pgRouting
   - [x] Create an account on <a target="_blank" href="https://travis-ci.org"> Travis </a> and on <a target="_blank" href="https://ci.appveyor.com"> AppVeyor </a>
   - [x] Be familiar with git
   - [x] Read carefully <a target="_blank" href="http://docs.pgrouting.org/doxy/2.4/index.html"> pgRouting Developer's Documentation </a>
   - [x] Read carefully [https://summerofcode.withgoogle.com/terms/student](https://summerofcode.withgoogle.com/terms/student)
     - [x] Write a [proposal](https://docs.google.com/document/d/1UAbERsM32ZaAaz1gjGeMVgi_PDB-bl5rFYtooU0V5WI/edit?usp=sharing)
     - [x] Click “I agree to this Participant Agreement”
   - [x] Read carefully [http://write.flossmanuals.net/gsocstudentguide/what-is-google-summer-of-code/](http://write.flossmanuals.net/gsocstudentguide/what-is-google-summer-of-code/)
   - [x] Read carefully [https://wiki.osgeo.org/wiki/Google_Summer_of_Code_Recommendations_for_Students](https://wiki.osgeo.org/wiki/Google_Summer_of_Code_Recommendations_for_Students)



# References
 
 1. "Boost Graph Library: Connected Components - 1.46.0", http://www.boost.org/doc/libs/1_46_0/libs/graph/doc/connected_components.html

 2. "Boost Graph Library: Strongly Connected Components - 1.46.0", http://www.boost.org/doc/libs/1_46_0/libs/graph/doc/strong_components.html

 3. "Boost Graph Library: Biconnected Components and Articulation Points - 1.46.0", http://www.boost.org/doc/libs/1_46_0/libs/graph/doc/biconnected_components.html

 4. "Boost Graph Library: Incremental Connected Components - 1.46.0", http://www.boost.org/doc/libs/1_46_0/libs/graph/doc/incremental_components.html

 5. "Tarjan's strongly connected components algorithm - Wikipedia", https://en.wikipedia.org/wiki/Tarjan%27s_strongly_connected_components_algorithm

 6. "Disjoint sets - Wikipedia", https://en.wikipedia.org/wiki/Disjoint_sets
