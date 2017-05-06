# GSoC 2017 Rewrite TRSP

Welcome to the PgRouting wiki for TRSP.

## Abstract

In graph theory, the ​shortest path problem​ is the problem of finding a path between two vertices(or nodes) in a graph such that the sum of the weights of its constituent edges is minimized. In real life scenario, the road network is modeled as a graph where the graph's vertices correspond to road junctions and the edges correspond to road segments, each weighted by the positive length of its road segment.

A turn models a movement from one edge element to another. Often turns are created to increase the cost of making the movement, or prohibit the turn entirely. For example, a turn feature representing a left-hand turn at an intersection could be assigned a cost of 30 seconds to model the average time it takes for the left-turn light to change to green. Similarly, a restriction attribute could read a field value from a turn feature to prohibit it. This is useful when
the turning movement is posted as illegal (no left turns).

## State of the project before GSoC

TRSP is implemented in PgRouting but the code has issues which are not fixed as yet. Wrappers are added to the codebase that enhance the functionality of TRSP but fail to fix the issues. The following functionality is added through the use of wrappers:-
+ pgr_dijkstraTRSP(one to one) (aka pgr_trsp)
+ pgr_withPointsTRSP(one to one) (aka pgr_trsp)
+ pgr_dijkstraViaTRSP() (aka pgr_trspViaVertices)
+ pgr_withPointsViaTRSP() (aka pgr_trspViaEdges)

[Here](https://github.com/pgRouting/pgrouting/wiki/Notes-on-pgr_trsp--(2.3.2-release))​ is the link to a wiki page that describes the issues associated with the current implementation of the pgr_trsp code in PgRouting.

## Biography

+ **Name**: Vidhan Jain

+ **Country**: India

+ **School**: The LNM Institute of Information Technology

+ **Degree**: B Tech. in Computer Science & Engineering

+ **Email**: vidhanj1307@gmail.com

## Project

+ [Project Proposal](https://github.com/vidhan13j07/GSOC17-Proposal/blob/master/proposal.pdf)

## Plans

### Community Bonding

## Reports
