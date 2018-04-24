# Content

* [Proposal](https://github.com/pgRouting/pgrouting/wiki/_new#proposal)
    * [Brief Description](https://github.com/pgRouting/pgrouting/wiki/_new#brief-description)
    * [State of the project before GSoC](https://github.com/pgRouting/pgrouting/wiki/_new#state-of-the-project-before-gsoc)
    * [Proposal Pdf](https://github.com/pgRouting/pgrouting/wiki/_new#proposal-pdf)
* [Branch](https://github.com/pgRouting/pgrouting/wiki/_new#branch)
* [Reports](https://github.com/pgRouting/pgrouting/wiki/_new#reports)
    * [Community Bonding Period](https://github.com/pgRouting/pgrouting/wiki/_new#community-bonding-period)

# Proposal

## Brief Description

Graph Algorithms like Dijkstra’s single source shortest path algorithm are widely applied in many routing applications, but for the Large-scale graph, computation problem may arise. It may be beneficial to exploit the high-performance parallel computing system, by implementing distributed graph algorithms in pgRouting.

This project aims to add Parallel Dijkstra’s Algorithm using Parallel BGL functionalities and additionally a classical sequential graph algorithm namely, bellman_ford_shortest_paths to pgRouting.

## State of the project before GSoC
The current state of the pgRouting doesn’t support any parallel algorithm. Therefore, we may need to create a
separate branch for parallel algorithms in pgRouting.

## Proposal-pdf

[Project Proposal](https://drive.google.com/file/d/1OH9SfubKVAzaNVG2z98VdsvBh34osMMk/view?usp=sharing)

# Branch
https://github.com/pgRouting/pgrouting/tree/gsoc/bellford-pdijkstra

# Reports

## Community Bonding Period


**Task 1: Get familiar with C++**

Issue: https://github.com/codeSG/pgrouting/issues/2
- [x] https://www.youtube.com/watch?v=eidEEmGLQcU
- [x] https://www.youtube.com/watch?v=u5senBJUkPc
- [x] https://www.youtube.com/watch?v=YnWhqhNdYyk
- [x] https://www.youtube.com/watch?v=1OEu9C51K2A
- [x] https://www.youtube.com/watch?v=xnqTKD8uD64
- [x] https://www.youtube.com/watch?v=86xWVb4XIyE
- [x] Make Report


**Task 2: Add demo function funnyDijkstra (codesgDijkstra)**

Issue:https://github.com/codeSG/pgrouting/issues/3#issue-310302148
- [x] Make a new branch (codesg_demo)
- [x] Make changes to add pgr_codesgDijkstra in that branch.
It created files in src, pgtap, sql, doc, include, test for codesgDijkstra function.

