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
     * [Community Bonding Period](#Community Bonding Period)
     * [Pre-Bonding Period](#Pre-Bonding Period)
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

 ## Pre Bonding

  ### Get familiar with C++

  ### Improve proposal

  ### Study git branching model & commands

   links to study:

  ### Get familiar with pgRouting on Github

  ### Initial tasks

# References

 1. "Topological sorting From Wikipedia, the free encyclopedia", https://en.wikipedia.org/wiki/Topological_sorting

 2. "transitive closure From Wikipedia, the free encyclopedia", https://en.wikipedia.org/wiki/Transitive_closure

 3. "Dominator_(graph_theory)#Algorithms From Wikipedia, the free encyclopedia.", https://en.wikipedia.org/wiki/Dominator_(graph_theory)#Algorithms

 4. "DAG From th7.com", https://m.baidu.com/tc?from=bd_graph_mm_tc&srd=1&dict=20&src=http%3A%2F%2Fwww.th7.cn%2Fweb%2Fjs%2F201608%2F179332.shtml&sec=1554819720&di=302233a63ff9bbd4

 5. "lengtarj Persudo code & implement figuresa", https://www.cl.cam.ac.uk/~mr10/lengtarj.pdf

 6. "pgr_bdDijkstra Documentation", https://docs.pgrouting.org/dev/en/pgr_bdDijkstra.html

 7. "pgRouting Sample Data", https://docs.pgrouting.org/dev/en/sampledata.html
