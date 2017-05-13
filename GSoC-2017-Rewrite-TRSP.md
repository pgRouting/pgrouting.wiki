# GSoC 2017 Rewrite TRSP

Welcome to the PgRouting wiki for TRSP.

# Contents of the Wiki
 * [Abstract](#abstract)
 * [State of the project before GSoC](#state-of-the-project-before-gsoc)
 * [Biography](#biography)
   * [Name](#name)
   * [Country](#country)
   * [School](#school)
   * [Degree](#degree)
   * [Email](#email)
 * [Project](#project)
 * [Plans](#plans)
   * [Community Bonding](#community-bonding)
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
 * [References](#references)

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

 ### Week 12

 ### Week 11

 ### Week 10

 ### Week 9

 ### Week 8

 ### Week 7

 ### Week 6

 ### Week 5

 ### Week 4

 ### Week 3

 ### Week 2

 ### Week 1

# References

 - CppCon 2015: Michael VanLoon [“STL Algorithms in Action”](https://www.youtube.com/watch?v=eidEEmGLQcU)