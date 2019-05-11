# Table of Contents
 * [Proposal](#proposal)
     * [Brief Description](#brief-description)
     * [State of the project before GSoC](#state-of-the-project-before-gsoc)
     * [Proposal pdf](#proposal-pdf)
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
         * [Get familiar with C++](#get-familiar-with-c-1)
         * [Improve proposal](#improve-proposal)
         * [Study git branching model & commands](#study-git-branching-model--commands)
         * [Get familiar with pgRouting on Github](#get-familiar-with-pgrouting-on-github)
         * [Initial tasks](#initial-tasks)
 * [References](#references)

# Proposal

## Brief Description

My project will focus on implementing:
 - topological sort. Topological sort is a sorting algorithm. It is a linear ordering of its vertices such that for every directed edge uv from vertex u to vertex v, u comes before v in the ordering.[1]
 - transitive closure. The concept of transitive closure can be thought of as constructing a data structure that makes it possible to answer reachability questions. That is, can one get from node a to node d in one or more hops? A binary relation tells you only that node a is connected to node b, and that node b is connected to node c, etc.[2]
lengauer tarjan dominator tree
 - dominator tree. A dominator tree is a tree where each node's children are those nodes it immediately dominates. Because the immediate dominator is unique, it is a tree. The start node is the root of the tree.[3]

I propose to add the above 3 algorithms into pgRouting during the GSoC period.

## State of the project before GSoC

pgRouting currently does not have these algorithms implemented. 

Topological sort is a common sorting algorithm of graph. However, a single standard function does not exist.  

Floyd’s algorithm implemented in pgRouting can also answer reachability question. However, it has a higher run-time complexity. Transitive closure is required

Also lengauer tarjan dominator tree is not implemented before in pgRouting. So far, a single standard function does not exist.

## Proposal pdf

[Project proposal](https://docs.google.com/document/d/15C_hcTWQPeBqm2i3xmxIQUKglDugb0r_7sXN7JGEPDU)

## Slides

# Branch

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

  ### Study git branching model & commands

   links to study:

   - [x] [http://nvie.com/posts/a-successful-git-branching-model/](http://nvie.com/posts/a-successful-git-branching-model/)
   - [x] [https://git-scm.com/doc](https://git-scm.com/doc)

  ### Get familiar with pgRouting on Github
  ### Initial tasks

# References
 
 1. "Boost Graph Library: Connected Components - 1.46.0", http://www.boost.org/doc/libs/1_46_0/libs/graph/doc/connected_components.html

 2. "Boost Graph Library: Strongly Connected Components - 1.46.0", http://www.boost.org/doc/libs/1_46_0/libs/graph/doc/strong_components.html

 3. "Boost Graph Library: Biconnected Components and Articulation Points - 1.46.0", http://www.boost.org/doc/libs/1_46_0/libs/graph/doc/biconnected_components.html

 4. "Boost Graph Library: Incremental Connected Components - 1.46.0", http://www.boost.org/doc/libs/1_46_0/libs/graph/doc/incremental_components.html

 5. "Tarjan's strongly connected components algorithm - Wikipedia", https://en.wikipedia.org/wiki/Tarjan%27s_strongly_connected_components_algorithm

 6. "Disjoint sets - Wikipedia", https://en.wikipedia.org/wiki/Disjoint_sets

 7. "Bridge (graph theory) - Wikipedia", https://en.wikipedia.org/wiki/Bridge_(graph_theory)

 8. "Biconnected component - Wikipedia", https://en.wikipedia.org/wiki/Biconnected_component
