# Table of Contents
 * [Proposal](#proposal)
     * [Brief Description](#brief-description)
     * [State of the project before GSoC](#state-of-the-project-before-gsoc)
     * [Proposal pdf](#proposal-pdf)
     * [Slides](#slides)
 * [Branch](#branch)
 * [Reports](#reports)
     * [Week 12](#week-12)
         * [Fix documentation and prepare for final evaluation](#fix-documentation-and-prepare-for-final-evaluation)
     * [Week 11](#week-11)
         * [Improve the code and docs](#improve-the-code-and-docs)
     * [Week 10](#week-10)
         * [Documentation and tests of pgr_bridges](#documentation-and-tests-of-pgr_bridges)
         * [Fix AppVoyer](#fix-appvoyer)
     * [Week 9](#week-9)
         * [Implement pgr_bridges](#implement-pgr_bridges)
     * [Week 8](#week-8)
         * [Graph partition](#graph-partition)
         * [Connected-component labeling](#connected-component-labeling)
         * [Bridge](#bridge)
     * [Week 7](#week-7)
         * [Implement pgr_articulationPoints](#implement-pgr_articulationpoints)
     * [Week 6](#week-6)
         * [Fix mapbender chinese images](#fix-mapbender-chinese-images)
         * [Improve code and documentation](#improve-code-and-documentation)
     * [Week 5](#week-5)
         * [Write documentation for components functions](#write-documentation-for-components-functions)
         * [Extend Pgr_base_graph to fix duplicates](#extend-pgr_base_graph-to-fix-duplicates)
     * [Week 4](#week-4)
         * [Implement pgr_biconnectedComponents](#implement-pgr_biconnectedcomponents)
         * [Improve code of connected components and strongly connected components](#improve-code-of-connected-components-and-strongly-connected-components)
     * [Week 3](#week-3)
         * [Create documentation tests for pgr_strongComponentsV](#create-documentation-tests-for-pgr_strongcomponentsv)
         * [Implement pgr_strongComponentsV](#implement-pgr_strongcomponentsv)
     * [Week 2](#week-2)
         * [Implement pgr_connectedCompoentsV](#implement-pgr_connectedcompoentsv)
         * [Keep up-to-date with develop](#keep-up-to-date-with-develop)
         * [Create new header file for components](#create-new-header-file-for-components)
     * [Week 1](#week-1)
         * [Create new structure named pgr_componentV_t](#create-new-structure-named-pgr_componentv_t)
         * [Create initial Template code](#create-initial-template-code)
     * [Bonding](#bonding)
         * [Fix the installation of PostGIS on AppVoyer](#fix-the-installation-of-postgis-on-appvoyer)
         * [Get familiar with C++](#get-familiar-with-c)
         * [Practice teamwork](#practice-teamwork)
         * [Set up my wiki page](#set-up-my-wiki-page)
         * [GSoC practice linting](#gsoc-practice-linting)
     * [Pre Bonding](#pre-bonding)
         * [Get familiar with C++](#get-familiar-with-c-1)
         * [Improve proposal](#improve-proposal)
         * [Study git branching model & commands](#study-git-branching-model--commands)
         * [Fix warning](#fix-warning)
         * [Get familiar with pgRouting on Github](#get-familiar-with-pgrouting-on-github)
         * [Initial tasks](#initial-tasks)
 * [References](#references)

# Proposal

## Brief Description

Connected components algorithms are used to analyze graph and solve problems (like 2-satisfiability problem). There are three parts of connected components algorithms in the Boost Graph Library (BGL), 

 - Connected components algorithm. A connected component of an undirected graph is a set of vertices that all reachable from each other.
 - Strongly connected components algorithm. A strongly connected components of an directed graph is a set of vertices that all reachable from each other.
 - Biconnected components algorithm. The biconnected components of a graph are the maximal subsets of vertices such that removal of a vertex from a particular component will not disconnect the component.

This project aims to add those functionalities to pgRouting.

## State of the project before GSoC

Previously there is no functionality which analyzes connected components in the library.

## Proposal pdf

[Project proposal](https://drive.google.com/open?id=1UAbERsM32ZaAaz1gjGeMVgi_PDB-bl5rFYtooU0V5WI)

## Slides

 - [Connected components](https://docs.google.com/presentation/d/1MVKQR8DkmqhwaP57WSFStvU_kGuYzVUUcJPrhPjNRqg/present#slide=id.g1ee22e81a9_0_58)
 - [Strongly connected components](https://docs.google.com/presentation/d/1lbhAmmRm-a3IAZ3VahQOsA6SaH29ddOnFsoNTOHkGcE/present#slide=id.p)
 - [Biconnected components](https://docs.google.com/presentation/d/1XjL5RvCXbLozcczPv6_laEmjLx6xFGi1kWQQ_q-bXTo/present?slide=id.p)
 - [Articulation Points](https://docs.google.com/presentation/d/1nXxZ1-ty3EM08PSIb3-7uvL1eFDJeVuPlE8T20gBHdo/present?slide=id.g24590b898f_0_81)
 - [Bridges](https://docs.google.com/presentation/d/1jGgleYyBf-3WQN28nm1k4MWFp54rDUu-bDhMNUxXH2Y/present?slide=id.p)
 

# Branch

[https://github.com/pgRouting/pgrouting/tree/gsoc-component](https://github.com/pgRouting/pgrouting/tree/gsoc-component)

# Reports

 ## Week 12

  ### Fix documentation and prepare for final evaluation
   PR: [https://github.com/pgRouting/pgrouting/pull/918](https://github.com/pgRouting/pgrouting/pull/918)
   - [x] added index in docs
   - [x] removed Minimal Use
   - [x] updated articulation points & bridges in repo ExampleCode
   - [x] updated images in repo ExampleCode
   - [x] wrote slides for articulation points & bridges

 ## Week 11

  ### Improve the code and docs
   PR: [https://github.com/pgRouting/pgrouting/pull/902](https://github.com/pgRouting/pgrouting/pull/902)
   - [x] fix links in docs
   - [x] lint the code
   - [x] fix AppVeyor warnings
   - [x] remove the V from the name of the functions

 ## Week 10

  ### Documentation and tests of pgr_bridges
   PR: [https://github.com/pgRouting/pgrouting/pull/892](https://github.com/pgRouting/pgrouting/pull/892)
   - [x] wrote documentation of ```pgr_bridges```
   - [x] create documentation tests of ```pgr_bridges```
   - [x] modified ```CMakeLists.txt```
   - [x] fixed documentation warnings
   - [x] created images for ```pgr_bridges```

  ### Fix AppVoyer
   PR: [https://github.com/pgRouting/pgrouting/pull/892](https://github.com/pgRouting/pgrouting/pull/892)
   - [x] changed ```PG_VERSION``` to ```2.3.3```
   - [x] merged ```upstream/develop```
   - [x] changed ```PG_VERSION``` to ```2.3.2```

 ## Week 9

  ### Implement pgr_bridges
   PR: [https://github.com/pgRouting/pgrouting/pull/886](https://github.com/pgRouting/pgrouting/pull/886)
   - [x] created & modified ```.c``` & ```_driver.cpp``` files
   - [x] created ```_driver.h``` and ```.sql``` files
   - [x] modified ```CMakeLists.txt```
   - [x] implemented bridges
   - [x] fixed compile errors

 ## Week 8

 **Report for three possible options for more functionality in pgRouting using the connected components functions.**

 ### Graph partition

  A k-way partition divides the vertex set into k smaller components. A good partition is defined as one in which the number (capacity) of edges running between separated components is small. The graph partition problem finds the best partition of a graph.

   Unfortunately, the graph partition problem is one of the NP-hard problems. And methods of this problem are complicated. In my opinion, this implementation would be very hard.

 ### Connected-component labeling

  Connected-component labeling divides vertices into connected subsets and labels each subset to one color. Connected-component labeling is widely used in computer vision (I think this application maybe is not suitable with pgRouting).

  There are two algorithms: One component at a time, Two-pass. The first algorithm is similar with connected_components in Boost. And the second one only works on 2-dimensional (images).

  The implementation of Two-pass algorithm would be hard.

 ### Bridge

  In graph theory, a bridge is an edge of a graph whose deletion increases its number of connected components.

  Tarjan's Bridge-Finding algorithm is a linear time algorithm for finding bridges in a graph. Unfortunately I didn't find a function for bridge in Boost. But I'm familiar with this algorithm.

  The difficulty of this implementation would be medium.

 ## Week 7

  ### Implement pgr_articulationPoints
   PR: [https://github.com/pgRouting/pgrouting/pull/877](https://github.com/pgRouting/pgrouting/pull/877)
   - [x] created & modified ```.c``` & ```_driver.cpp``` files
   - [x] created ```_driver.h``` and ```.sql``` files
   - [x] modified ```CMakeLists.txt```
   - [x] implemented articulation points by BGL
   - [x] fixed compile errors
   - [x] created documentation tests
   - [x] wrote documentation (including modified family page)
   - [x] fixed images

 ## Week 6

  ### Fix mapbender chinese images
   PR: [https://github.com/OSGeo/OSGeoLive-doc/pull/258](https://github.com/OSGeo/OSGeoLive-doc/pull/258)
   - [x] fixed some of the images names of mapbender in the Chinese translation
  
  ### Improve code and documentation
   PR 1: [https://github.com/pgRouting/pgrouting/pull/870)](https://github.com/pgRouting/pgrouting/pull/870)  
   PR 2: [https://github.com/pgRouting/pgrouting/pull/875](https://github.com/pgRouting/pgrouting/pull/875)
   - [x] lint the code of components
   - [x] fix code warnings
   - [x] fix documentation warnings
   - [x] add examples to family page
   - [x] add images for examples in family page


 ## Week 5

  ### Write documentation for components functions
   PR: [https://github.com/pgRouting/pgrouting/pull/866](https://github.com/pgRouting/pgrouting/pull/866)
   - [x] added components functions to ```release_notes.rst``` and ```proposed.rst```
   - [x] wrote Synopsis & Characteristics & Signatures & See also (cc)
   - [x] made family page
   - [x] wrote documentation of scc
   - [x] wrote documentation of bcc

  ### Extend Pgr_base_graph to fix duplicates
   PR: [https://github.com/pgRouting/pgrouting/pull/865](https://github.com/pgRouting/pgrouting/pull/865)
   - [x] created ```pgr_componentsGraph.hpp``` file and extended ```Pgr_base_graph``` in it
   - [x] fixed duplicates
   - [x] modified ```_driver.cpp``` (connected and biconnected)
   - [x] created documentation tests for biconnected components

 ## Week 4

  ### Implement pgr_biconnectedComponents
   PR: [https://github.com/pgRouting/pgrouting/pull/862](https://github.com/pgRouting/pgrouting/pull/862)
   - [x] generated ```.c``` & ```_driver.cpp``` files
   - [x] modified ```.c``` & ```_driver.cpp``` files
   - [x] created ```_rt.h``` file
   - [x] created ```_driver.h``` and ```.sql``` files
   - [x] used ```identifier``` instead of ```node``` and ```edge```
   - [x] implemented biconnected components by BGL

  ### Improve code of connected components and strongly connected components
   PR: [https://github.com/pgRouting/pgrouting/pull/858](https://github.com/pgRouting/pgrouting/pull/858)
   - [x] changed to ```pgr_componentsV_rt```
   - [x] removed ```V_to_id```
   - [x] removed ```sort_cmp``` & used lamda
   - [x] changed to ```sort``` and ```stable_sort```
   - [x] changed to range loop
   - [x] fixed appvoyer

 ## Week 3

  ### Create documentation tests for pgr_strongComponentsV

   PR: [https://github.com/pgRouting/pgrouting/pull/855](https://github.com/pgRouting/pgrouting/pull/855)
   - [x] created ```.test.sql``` file and ```.result``` file
   - [x] modified ```test.conf```
   - [x] generated ```.queries``` file by ```algorithm-tester.pl```

  ### Implement pgr_strongComponentsV

   PR: [https://github.com/pgRouting/pgrouting/pull/853](https://github.com/pgRouting/pgrouting/pull/853)
   - [x] copied code from ```pgr_connectedComponentsV```
   - [x] modified C/C++ files (including header)
   - [x] changed undirected graph to directed graph
   - [x] added ```pgr_strongComponentsV``` to CMakeLists
   - [x] created sql file
   - [x] fixed compile errors

 ## Week 2
  
  ### Implement pgr_connectedCompoentsV

   PR: [https://github.com/pgRouting/pgrouting/pull/815](https://github.com/pgRouting/pgrouting/pull/815)
   - [x] implemented ```pgr_connectedComponentsV``` by BGL
   - [x] created ```std::map``` (V_to_id) for mapping
   - [x] made node number be correct
   - [x] made component number be correct
   - [x] sorted results
   - [x] made ```n_seq``` number be correct
   - [x] changed function names and variable names
   - [x] linted the code

  ### Keep up-to-date with develop

   PR: [https://github.com/pgRouting/pgrouting/pull/812](https://github.com/pgRouting/pgrouting/pull/812)
   - [x] created new branch (test/merge), and worked on that branch
   - [x] moved documentation files to new location
   - [x] moved queies file to new location
   - [x] changed the name of this object to shorter name (connectedComponentsV -> components)
   - [x] fixed directory name
   - [x] fixed ```CMakeLists.txt```

  ### Create new header file for components

   PR: [https://github.com/pgRouting/pgrouting/pull/812](https://github.com/pgRouting/pgrouting/pull/812)
   - [x] copied from dijkstra
   - [x] modified class names & author info
   - [x] modified C/C++ files to use ```pgr_components.hpp```
   - [x] wrapped the unused code
   - [x] deleted the unused code

 ## Week 1

  ### Create new structure named pgr_componentV_t

   PR: [https://github.com/pgRouting/pgrouting/pull/805](https://github.com/pgRouting/pgrouting/pull/805)
   - [x] created ```pgr_componentV_t```
   - [x] modified C & C++ files using the new structure
   - [x] deleted the line that compiler complains & added TODO

  ### Create initial Template code

   PR: [https://github.com/pgRouting/pgrouting/pull/804](https://github.com/pgRouting/pgrouting/pull/804)
   - [x]  Added initial code for ```pgr_connectedComponentsV```
   - [x]  fixed parameters
   - [x]  wrote comments & TODO
   - [x]  fixed ```fn_dijkstra.dijkstra```
   - [x]  modified ```test.conf``` to remove tests

 ## Bonding

  ### Fix the installation of PostGIS on AppVoyer

   - [x] AppVeyor: changed ```PG_VERSION``` to ```2.3.2``` in the build because ```2.3.1``` is no longer availabe.
Here is the contents of the site where it gets the binaires http://winnie.postgis.net/download/windows/pg94/buildbot/
   - [x] updated to latest changes on develop

  ### Get familiar with C++
   
   Watch videos about C++:

   - [x] [https://www.youtube.com/watch?v=1OEu9C51K2A](https://www.youtube.com/watch?v=1OEu9C51K2A)
   - [x] [https://www.youtube.com/watch?v=YnWhqhNdYyk](https://www.youtube.com/watch?v=YnWhqhNdYyk)
   - [x] [https://www.youtube.com/watch?v=u5senBJUkPc](https://www.youtube.com/watch?v=u5senBJUkPc)

  ### Practice teamwork
   
   - [x] use ```create.sh``` to create my dijkstra
   - [x] make a PR to Vicky's fork 
   - [x] fix appvoyer

  ### Set up my wiki page

   A wiki page contains

   - [x] A brief introduction about your project
   - [x] Plan for the week
   - [x] A detailed list of tasks you need to accomplish during the week
   - [x] Links to your weekly reports

   Table of contents

   **Links, don't open a page, must be in the same page**.

   - [x] Have a look at 
     - https://github.com/pgRouting/pgrouting/wiki/GSoC-2016-Contraction#table-of-contents
     - https://github.com/pgRouting/pgrouting/wiki/GSoC-2016-Flow#table-of-contents

   Weekly reports

   **Send a report to the mailing list and copy it to wiki page weekly**.
   **Do mention about my meetings with the mentors in the weekly reports**.

   - [x] Have a section which has the links to all the weekly report. For example, 
     - https://github.com/pgRouting/pgrouting/wiki/GSoC-2016-Contraction#status-reports
     - https://github.com/pgRouting/pgrouting/wiki/GSoC-2016-Flow#table-of-contents

  ### GSoC practice linting

   Learning the basics of linting code

   depart from develop: (updated the fork)
   ```
   git checkout develop
   git checkout -b lint/trsp
   git push
   ```
   do the linting
   ```
   git push
   ```
   and make a pull request to main repo's develop
   lint ```src/trsp/src/GraphDefinition.h```
   - [x] update my fork
   - [x] depart from develop
   - [x] linting
   - [x] make a pull request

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

 7. "Bridge (graph theory) - Wikipedia", https://en.wikipedia.org/wiki/Bridge_(graph_theory)

 8. "Biconnected component - Wikipedia", https://en.wikipedia.org/wiki/Biconnected_component
