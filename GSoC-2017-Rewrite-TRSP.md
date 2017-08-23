Welcome to the PgRouting wiki for TRSP.

# Contents of the Wiki
 * [Abstract](#abstract)
 * [State of the project before GSoC](#state-of-the-project-before-gsoc)
 * [Project Goal](#project-goal)
 * [Biography](#biography)
 * [Project](#project)
 * [Log of Pull Requests](#log-of-pull-requests)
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
 * [Third Evaluation Period](#third-evaluation-period)
 * [Second Evaluation Period](#second-evaluation-period)
 * [First Evaluation period](#first-evaluation-period) 
 * [Bonding Period](#bonding-period)
 * [Pre-Bonding Period](#pre-bonding-period)
 * [Timeline](#timeline)
   * [Community Bonding Period](#community-bonding-periodmay-5---may-30)
   * [Official Coding Period](#official-coding-periodmay-30---august-21)
     * [Official Coding Period Phase1](#official-coding-period-phase-1may-30---june-26)
     * [First Evaluation Period](#first-evaluation-periodjune-26---june-30)
     * [Official Coding Period Phase2](#official-coding-period-phase-2june-27---july-24)
     * [Second Evaluation Period](#second-evaluation-periodjuly-24---july-28)
     * [Official Coding Period Phase3](#official-coding-period-phase-3july-25---august-21)
     * [Final Evaluation Period](#final-evaluation-periodaugust-21---august-29)
 * [Meetings](#meetings) 
 * [Important Links](#important-links)
 * [References](#references)

## Abstract

In graph theory, the ​shortest path problem​ is the problem of finding a path between two vertices(or nodes) in a graph such that the sum of the weights of its constituent edges is minimized. In real life scenario, the road network is modeled as a graph where the graph's vertices correspond to road junctions and the edges correspond to road segments, each weighted by the positive length of its road segment.

A turn models a movement from one edge element to another. Often turns are created to increase the cost of making the movement, or prohibit the turn entirely. For example, a turn feature representing a left-hand turn at an intersection could be assigned a cost of 30 seconds to model the average time it takes for the left-turn light to change to green. Similarly, a restriction attribute could read a field value from a turn feature to prohibit it. This is useful when
the turning movement is posted as illegal (no left turns).

## State of the project before GSoC

TRSP is implemented in PgRouting but the code has issues which are not fixed as yet. Wrappers are added to the codebase that enhance the functionality of TRSP but fail to fix the issues. The following functionality is added through the use of wrappers:-
+ `pgr_dijkstraTRSP(one to one) (aka pgr_trsp)`
+ `pgr_withPointsTRSP(one to one) (aka pgr_trsp)`
+ `pgr_dijkstraViaTRSP() (aka pgr_trspViaVertices)`
+ `pgr_withPointsViaTRSP() (aka pgr_trspViaEdges)`

[Here](https://github.com/pgRouting/pgrouting/wiki/Notes-on-pgr_trsp--(2.3.2-release))​ is the link to a wiki page that describes the issues associated with the current implementation of the pgr_trsp code in PgRouting.

## Project Goal

* Complete `pgr_lineGraph` with code, tests and documentation.
* Modify dijktra code to consider costs on the vertices.
* `pgr_dijkstraTRSP` is out of scope.

## Biography

+ **Name**: Vidhan Jain

+ **Country**: India

+ **School**: The LNM Institute of Information Technology

+ **Degree**: B Tech. in Computer Science & Engineering

+ **Email**: vidhanj1307@gmail.com

## Project

+ [Project in GSoC Website](https://summerofcode.withgoogle.com/projects/#6450726403309568)

+ [Project Proposal](https://github.com/vidhan13j07/GSOC17-Proposal/blob/master/proposal.pdf)

+ [Github Branch](https://github.com/pgRouting/pgrouting/tree/gsoc/rewritetrsp)

+ [Github Project](https://github.com/pgRouting/pgrouting/projects/1)

+ [All Pull Requests](https://github.com/pgRouting/pgrouting/pulls?utf8=%E2%9C%93&q=is%3Apr%20author%3Avidhan13j07%20)

## Log Of Pull Requests

Pull request | Description | Date | Status
--- | --- | --- | ---
[#915](https://github.com/pgRouting/pgrouting/pull/915) | Add name and email-id to all the created files | August 19, 2017 | `Merged`
[#913](https://github.com/pgRouting/pgrouting/pull/913) | Add newly created images and remove the previous ones | August 18, 2017 | `Merged`
[#910](https://github.com/pgRouting/pgrouting/pull/910) | Graph to Line Graph (no weights) | August 17, 2017 | `Merged`
[#904](https://github.com/pgRouting/pgrouting/pull/904) | Added queries in doc of line Graph for undirected graph | August 14, 2017 | `Merged`
[#901](https://github.com/pgRouting/pgrouting/pull/901) | Add implementation of transformation of undirected graph to line graph | August 12, 2017 | `Merged`
[#899](https://github.com/pgRouting/pgrouting/pull/899) | Add `pgr_lineGraph` to the proposed.rst | August 10, 2017 | `Merged`
[#896](https://github.com/pgRouting/pgrouting/pull/896) | Add documentation for `pgr_lineGraph` | August 7, 2017 | `Merged`
[#885](https://github.com/pgRouting/pgrouting/pull/885) | Integrating `pgr_lineGraph` with `pgr_dijkstraTRSP` | July 28, 2017 | `Merged`
[#878](https://github.com/pgRouting/pgrouting/pull/878) | Implementation of `pgr_lineGraph` continued | July 16, 2017 | `Merged`
[#876](https://github.com/pgRouting/pgrouting/pull/876) | Implement `pgr_lineGraph` | July 10, 2017 | `Merged`
[#869](https://github.com/pgRouting/pgrouting/pull/869) | Update the `gsoc/rewritetrsp` branch with the `develop` branch code | July 5, 2017 | `Merged`
[#868](https://github.com/pgRouting/pgrouting/pull/868) | Add pgtap tests | July 5, 2017 | `Merged`
[#863](https://github.com/pgRouting/pgrouting/pull/863) | Logic to test whether graph conversion is required added | June 26, 2017 | `Merged`
[#860](https://github.com/pgRouting/pgrouting/pull/860) | Create `pgr_dijkstraTRSP.hpp` file | June 22, 2017 | `Merged`
[#859](https://github.com/pgRouting/pgrouting/pull/859) | Pass restriction parameter to `dijkstraTRSP_driver.cpp` | June 22, 2017 | `Merged`
[#834](https://github.com/pgRouting/pgrouting/pull/834) | Input the data from the restrict table | June 13, 2017 | `Merged`
[#833](https://github.com/pgRouting/pgrouting/pull/833) | Doc for `pgr_dijkstraTRSP` | June 13, 2017 | `Merged`
[#831](https://github.com/pgRouting/pgrouting/pull/831) | Add `pgr_dijkstraTRSP` to `proposed.rst`. | June 13, 2017 | `Merged`
[#827](https://github.com/pgRouting/pgrouting/pull/827) | Updating the upstream `gsoc/rewriteTRSP` branch | June 11, 2017 | `Merged` 
[#826](https://github.com/pgRouting/pgrouting/pull/826) | Fixing the lost CMakeLists.txt file | June 11, 2017 | `Closed`
[#822](https://github.com/pgRouting/pgrouting/pull/822) | Merging `pgr_dijkstraTRSP` code in `GsocDoc` branch for documentation purposes | June 9, 2017 | `Merged`
[#811](https://github.com/pgRouting/pgrouting/pull/811) | Relocating Documentation Files | June 6, 2017 | `Merged`
[#806](https://github.com/pgRouting/pgrouting/pull/806) | Template code for `pgr_dijkstraTRSP` | June 3, 2017 | `Merged`
[#802](https://github.com/pgRouting/pgrouting/pull/802) | Fixing the installation of POSTGIS on AppVeyor | May 27, 2017 | `Merged`
[#136](https://github.com/cvvergara/pgrouting/pull/136) | Adding `pgr_dijkstra` for practice | May 20, 2017 | `Merged`
[#792](https://github.com/pgRouting/pgrouting/pull/792) | Deleting `pgr_path_t` structure from `pgr_types.h` file | May 19, 2017 | `Merged`
[#787](https://github.com/pgRouting/pgrouting/pull/787) | Linting the code for TRSP based on the C and C++ google guidelines. | May 16, 2017 | `Merged`
[#740](https://github.com/pgRouting/pgrouting/pull/740) | Fix Warning in TRSP | March 1, 2017 | `Merged` 

## Reports
---
 ### Week 12

**1) TITLE**

Rewrite of Turn Restricted Shortest Path Algorithm in PgRouting

**2) SOFTWARE COMMUNITY**

PgRouting, under OSGeo.

**3) ABSTRACT**

In graph theory, the shortest path problem is the problem of finding a path between two vertices (or nodes) in a graph such that the sum of the weights of its constituent edges is minimized. In real life scenario, the road network is modeled as a graph where the graph's vertices correspond to road junctions and the edges correspond to road segments, each weighted by the positive length of its road segment.

A turn models a movement from one edge element to another. Often in the real world scenario, turn restrictions such as no-left-turn, no-right-turn etc. are imposed on the road network.

The aim of the project was to come up with a solution for calculating the shortest path from a given source node to a destination node in the graph containing turn restrictions.

**4) STATE BEFORE**

TRSP is implemented in PgRouting but the code has issues which are not fixed as yet.   

Wrappers are added to the codebase that enhance the functionality of TRSP but fail to fix the issues. The following functionality is added through the use of wrappers:-

- pgr_dijkstraTRSP(one to one) (aka pgr_trsp)
- pgr_withPointsTRSP(one to one) (aka pgr_trsp)
- pgr_dijkstraViaTRSP() (aka pgr_trspViaVertices)
- pgr_withPointsViaTRSP() (aka pgr_trspViaEdges)

Here is the link to a wiki page that describes the issues associated with the current implementation of the pgr_trsp code in PgRouting.

**5) THE ADDITION**

+ **Pgr_dijkstraTRSP:**

  - Implemented code that works when the resultant path from source to destination does not pass through restricted edges.
  - Some tests  for the pgr_dijkstraTRSP for the working case have been done.
  - Some documentation has been done.

+ **Pgr_lineGraph:**

  - Implemented code for pgr_lineGraph for unweighted graphs 
  - This functionality is to be used by the pgr_dijkstraTRSP.
  - Finished the user’s documentation
  - Finished the basic tests.

**6) PENDING WORK**

- Pgr_lineGraphWeighted needs to be implemented.
- Dijkstra algorithm needs to be applied on the weighted line graph.
- The above functions need to be incorporated to pgr_dijstraTRSP to process the paths when they pass through a restriction.

**7) LINKS**

- [Pull request with all the commits](https://github.com/pgRouting/pgrouting/pull/910)
- [Wiki Page](https://github.com/pgRouting/pgrouting/wiki/GSoC-2017-Rewrite-TRSP)
- [Diff changes](https://github.com/vidhan13j07/GSOC17-RewriteTRSP/blob/master/contributions.diff)
- [Documentation](http://docs.pgrouting.org/2.5/en/pgr_lineGraph.html)
- [Slides](https://docs.google.com/presentation/d/1TTSvKvF-a6P1WD_Aezc541vUHsoCUAQXMOfnBX3orcU/edit?usp=sharing)

---
 ### Week 11
   1. **What did you get done this week?**

      This week, I completed the implementation of `pgr_lineGraph` for undirected graphs.

       * Details along with the commit log can be found in [1]
       * Set of pull requests can be found in [2]

   2. **What am I going to achieve for next week?**

      In the coming week, I'll be working on the implementation of `pgr_weightedLineGraph`.
      
      Details of possible sub tasks can be found in [3]

   3. **Is there any blocking issue?**

      No, I am not blocked currently.
       * The wiki page can be found in [4]
       * The repository can be found in [5]
    
        [1] https://github.com/pgRouting/pgrouting/wiki/GSoC-2017-Rewrite-TRSP/#third-evaluation-period

        [2] https://github.com/pgRouting/pgrouting/wiki/GSoC-2017-Rewrite-TRSP/#log-of-pull-requests

        [3] https://github.com/pgRouting/pgrouting/wiki/GSoC-2017-Rewrite-TRSP#official-coding-period-phase-3july-25---august-21

        [4] https://github.com/pgRouting/pgrouting/wiki/GSoC-2017-Rewrite-TRSP

        [5] https://github.com/pgRouting/pgrouting/tree/gsoc/rewritetrsp

---
 ### Week 10
   I along with the mentors have decided to change the scope of the project.
   
   **New Scope**
   1. Complete `pgr_lineGraph` along with the tests and documentation.
   2. At an experimentation level, change the dijkstra code to also consider costs on vertices and/or work on supporting costs on vertices on dijkstra queries.
   3. `pgr_dijkstraTRSP` becomes out of scope.

   **Reasons**

   It turned out, that for making the proposal idea work, pgRouting needs some functionality that it does not have currently.
   - I already have code for `pgr_dijkstraTRSP` that work when the path does not pass through a restriction.
   - I am in the process of making `pgr_lineGraph` for unweighted graphs.
   - `pgr_lineGraphWeighted` which considers weights on graphs.
   - Currently pgRouting supports dijkstra queries where only edges have costs and is missing support on costs with vertices. 

   1. **What did you get done this week?**

      This week, I completed the documentation of `pgr_lineGraph`. Also, fixed a major bug in its implementation.

       * Details along with the commit log can be found in [1]
       * Set of pull requests can be found in [2]

   2. **What am I going to achieve for next week?**

      In the coming week, I'll be working on the implementation of Dijktra that considers costs on vertices.
      
      Details of possible sub tasks can be found in [3]

   3. **Is there any blocking issue?**

      No, I am not blocked currently.
       * The wiki page can be found in [4]
       * The repository can be found in [5]
    
        [1] https://github.com/pgRouting/pgrouting/wiki/GSoC-2017-Rewrite-TRSP/#third-evaluation-period

        [2] https://github.com/pgRouting/pgrouting/wiki/GSoC-2017-Rewrite-TRSP/#log-of-pull-requests

        [3] https://github.com/pgRouting/pgrouting/wiki/GSoC-2017-Rewrite-TRSP#official-coding-period-phase-3july-25---august-21

        [4] https://github.com/pgRouting/pgrouting/wiki/GSoC-2017-Rewrite-TRSP

        [5] https://github.com/pgRouting/pgrouting/tree/gsoc/rewritetrsp
---
 ### Week 9
   1. **What did you get done this week?**

      This week, I completed the integration of `pgr_lineGraph` with `pgr_dijkstraTRSP`. I also added the code to remove the restricted edges of size `2` from the line Graph.

       * Details along with the commit log can be found in [1]
       * Set of pull requests can be found in [2]

   2. **What am I going to achieve for next week?**

      In the coming week, I'll be working on the implementation of Dijktra in the Line Graph.
      
      Details of possible sub tasks can be found in [3]

   3. **Is there any blocking issue?**

      No, I am not blocked currently.
       * The wiki page can be found in [4]
       * The repository can be found in [5]
    
        [1] https://github.com/pgRouting/pgrouting/wiki/GSoC-2017-Rewrite-TRSP/#third-evaluation-period

        [2] https://github.com/pgRouting/pgrouting/wiki/GSoC-2017-Rewrite-TRSP/#log-of-pull-requests

        [3] https://github.com/pgRouting/pgrouting/wiki/GSoC-2017-Rewrite-TRSP#official-coding-period-phase-3july-25---august-21

        [4] https://github.com/pgRouting/pgrouting/wiki/GSoC-2017-Rewrite-TRSP

        [5] https://github.com/pgRouting/pgrouting/tree/gsoc/rewritetrsp
---
 ### Week 8
   1. **What did you get done this week?**

      This week, I implemented the logic to convert the given graph into its corresponding Line Graph.

       * Details along with the commit log can be found in [1]
       * Set of pull requests can be found in [2]

   2. **What am I going to achieve for next week?**

      I'll work on the integration of `pgr_lineGraph` and `pgr_dijkstraTRSP` as well as on the implementation of Dijktra on the Line Graph in the coming week.
      
      Details of possible sub tasks can be found in [3]

   3. **Is there any blocking issue?**

      No, I am not blocked currently.
       * The wiki page can be found in [4]
       * The repository can be found in [5]
    
        [1] https://github.com/pgRouting/pgrouting/wiki/GSoC-2017-Rewrite-TRSP/#second-evaluation-period

        [2] https://github.com/pgRouting/pgrouting/wiki/GSoC-2017-Rewrite-TRSP/#log-of-pull-requests

        [3] https://github.com/pgRouting/pgrouting/wiki/GSoC-2017-Rewrite-TRSP#official-coding-period-phase-3july-25---august-21

        [4] https://github.com/pgRouting/pgrouting/wiki/GSoC-2017-Rewrite-TRSP

        [5] https://github.com/pgRouting/pgrouting/tree/gsoc/rewritetrsp

---
 ### Week 7
   1. **What did you get done this week?**

      This week, I started with the implementation to convert the given graph to Line graph as `pgr_LineGraph` function in PgRouting.

       * Details along with the commit log can be found in [1]
       * Set of pull requests can be found in [2]

   2. **What am I going to achieve for next week?**

      I hope to complete the implementation of `pgr_LineGraph` and its integration with the `pgr_dijkstraTRSP`.
      
      Details of possible sub tasks can be found in [3]

   3. **Is there any blocking issue?**

      No, I am not blocked currently.
       * The wiki page can be found in [4]
       * The repository can be found in [5]
    
        [1] https://github.com/pgRouting/pgrouting/wiki/GSoC-2017-Rewrite-TRSP/#second-evaluation-period

        [2] https://github.com/pgRouting/pgrouting/wiki/GSoC-2017-Rewrite-TRSP/#log-of-pull-requests

        [3] https://github.com/pgRouting/pgrouting/wiki/GSoC-2017-Rewrite-TRSP#official-coding-period-phase-2june-27---july-24

        [4] https://github.com/pgRouting/pgrouting/wiki/GSoC-2017-Rewrite-TRSP

        [5] https://github.com/pgRouting/pgrouting/tree/gsoc/rewritetrsp
---
 ### Week 6

   1. **What did you get done this week?**

      This week, I designed the pgtap tests using the sample test graph to test the `dijkstraTRSP` functionality.

       * Details along with the commit log can be found in [1]
       * Set of pull requests can be found in [2]

   2. **What am I going to achieve for next week?**

      I hope to overcome the blockade and implement the `Line graph` conversion functionality.
      
      Details of possible sub tasks can be found in [3]

   3. **Is there any blocking issue?**

      Currently I am blocked with [this](https://github.com/pgRouting/pgrouting/issues/873) issue.
       * The wiki page can be found in [4]
       * The repository can be found in [5]
    
        [1] https://github.com/pgRouting/pgrouting/wiki/GSoC-2017-Rewrite-TRSP/#second-evaluation-period

        [2] https://github.com/pgRouting/pgrouting/wiki/GSoC-2017-Rewrite-TRSP/#log-of-pull-requests

        [3] https://github.com/pgRouting/pgrouting/wiki/GSoC-2017-Rewrite-TRSP#official-coding-period-phase-2june-27---july-24

        [4] https://github.com/pgRouting/pgrouting/wiki/GSoC-2017-Rewrite-TRSP

        [5] https://github.com/pgRouting/pgrouting/tree/gsoc/rewritetrsp
---
 ### Week 5
 
   1. **What did you get done this week?**

      This week, I debugged the logic that I created last week to verify the result of `pgr_dijkstra` of turn restrictions using unit tests. I also created a `Restriction` class in C++ that will act as a container to store the values of `Restrict_t` in C.

       * Details can be found in [1]
       * Set of pull requests can be found in [2]

   2. **What am I going to achieve for next week?**

      I'll be implementing the main functionality to calculate the valid path in case `pgr_dijkstra` fails to find that.
      
      Details of possible sub tasks can be found in [3]

   3. **Is there any blocking issue?**

      I have had issues with my laptop screen and I couldn't work for the past 2-3 days due to that. I think it will take 2-3 more days to fix that, so I am blocked due to that.
       * The wiki page can be found in [4]
       * The repository can be found in [5]
    
        [1] https://github.com/pgRouting/pgrouting/wiki/GSoC-2017-Rewrite-TRSP/#second-evaluation-period

        [2] https://github.com/pgRouting/pgrouting/wiki/GSoC-2017-Rewrite-TRSP/#log-of-pull-requests

        [3] https://github.com/pgRouting/pgrouting/wiki/GSoC-2017-Rewrite-TRSP#official-coding-period-phase-2june-27---july-24

        [4] https://github.com/pgRouting/pgrouting/wiki/GSoC-2017-Rewrite-TRSP

        [5] https://github.com/pgRouting/pgrouting/tree/gsoc/rewritetrsp
---
 ### Week 4

   1. **What did you get done this week?**

      This week, I created `pgr_dijkstraTRSP.hpp` file which will hold the main logic of the `dijkstraTRSP`. In certain scenarios, the result returned by dijkstra may not contain restriction. I had also implemented the logic to determine whether the result returned by `dijkstra` contains a turn restriction. 

       * Details can be found in [1]
       * Set of pull requests can be found in [2]

   2. **What am I going to achieve for next week?**

      I'll be implementing the functionality to convert a given graph into its corresponding Line graph in the coming week.
      
      Details of possible sub tasks can be found in [3]

   3. **Is there any blocking issue?**

      Currently, I am not blocked on anything.
       * The wiki page can be found in [4]
       * The repository can be found in [5]
    
        [1] https://github.com/pgRouting/pgrouting/wiki/GSoC-2017-Rewrite-TRSP/#first-evaluation-period

        [2] https://github.com/pgRouting/pgrouting/wiki/GSoC-2017-Rewrite-TRSP/#log-of-pull-requests

        [3] https://github.com/pgRouting/pgrouting/wiki/GSoC-2017-Rewrite-TRSP#official-coding-period-phase-2june-27---july-24

        [4] https://github.com/pgRouting/pgrouting/wiki/GSoC-2017-Rewrite-TRSP

        [5] https://github.com/pgRouting/pgrouting/tree/gsoc/rewritetrsp
---
 ### Week 3

I had been busy this week due to certain family issues so I couldn't achieve the desired goal for this week.

   1. **What did you get done this week?**

      I implemented the functionality to input the data from the restriction table implemented in postgresql into C/C++ data structures.

       * Details can be found in [1]
       * Set of pull requests can be found in [2]

   2. **What am I going to achieve for next week?**

      I hope to implement the functionality to convert a given graph into its corresponding Line graph alongwith some unit tests in the coming week.
      
      Details of possible sub tasks can be found in [3]

   3. **Is there any blocking issue?**

      Currently, I am not blocked on anything.
       * The wiki page can be found in [4]
       * The repository can be found in [5]
    
        [1] https://github.com/pgRouting/pgrouting/wiki/GSoC-2017-Rewrite-TRSP/#first-evaluation-period

        [2] https://github.com/pgRouting/pgrouting/wiki/GSoC-2017-Rewrite-TRSP/#log-of-pull-requests

        [3] https://github.com/pgRouting/pgrouting/wiki/GSoC-2017-Rewrite-TRSP/#official-coding-period-phase-1may-30---june-26

        [4] https://github.com/pgRouting/pgrouting/wiki/GSoC-2017-Rewrite-TRSP

        [5] https://github.com/pgRouting/pgrouting/tree/gsoc/rewritetrsp
---
 ### Week 2
   1. **What did you get done this week?**

      I created the restrict table to store the restrictions in Postgresql. I also implemented a lot of pgtap tests that returned empty result in various scenarios. 

       * Details can be found in [1]
       * Set of pull requests can be found in [2]

   2. **What am I going to achieve for next week?**

      I hope to implement the functionality to convert a given graph into its corresponding Line graph alongwith some unit tests in the coming week.
      
      Details of possible sub tasks can be found in [3]

   3. **Is there any blocking issue?**

      Currently, I am not blocked on anything.
       * The wiki page can be found in [4]
       * The repository can be found in [5]
    
        [1] https://github.com/pgRouting/pgrouting/wiki/GSoC-2017-Rewrite-TRSP/#first-evaluation-period

        [2] https://github.com/pgRouting/pgrouting/wiki/GSoC-2017-Rewrite-TRSP/#log-of-pull-requests

        [3] https://github.com/pgRouting/pgrouting/wiki/GSoC-2017-Rewrite-TRSP/#official-coding-period-phase-1may-30---june-26

        [4] https://github.com/pgRouting/pgrouting/wiki/GSoC-2017-Rewrite-TRSP

        [5] https://github.com/pgRouting/pgrouting/tree/gsoc/rewritetrsp

---
 ### Week 1
   1. **What did you get done this week?**
      I generated the initial code for `pgr_dijkstraTRSP` using the template `pgr_dijkstra` code. I also learnt about the testing mechanism used in pgRouting. I learnt to use pgtap to create unit tests and also implemented pgtap tests for the `pgr_dijkstraTRSP` function.
       * Details can be found in [1]
       * Set of pull requests can be found in [2]

   2. **What am I going to achieve for next week?**

      I hope to complete the design of the restrictions table and implement the `C` code that reads and executes the queries from Postgresql.
      
      Details of possible sub tasks can be found in [3]

   3. **Is there any blocking issue?**

      I am currently blocked on designing the restrictions table since that needs to be as generic as possible.
       * The wiki page can be found in [4]
       * The repository can be found in [5]
    
        [1] https://github.com/pgRouting/pgrouting/wiki/GSoC-2017-Rewrite-TRSP/#first-evaluation-period

        [2] https://github.com/pgRouting/pgrouting/wiki/GSoC-2017-Rewrite-TRSP/#project

        [3] https://github.com/pgRouting/pgrouting/wiki/GSoC-2017-Rewrite-TRSP/#official-coding-period-phase-1may-30---june-26

        [4] https://github.com/pgRouting/pgrouting/wiki/GSoC-2017-Rewrite-TRSP

        [5] https://github.com/pgRouting/pgrouting/tree/gsoc/rewritetrsp

---
 ## Third Evaluation Period
* _**Aug 14 - Aug 21**_
   - [x] Update queries to be used in Line Graph documentation([#904](https://github.com/pgRouting/pgrouting/pull/904))
   - [x] Update develop branch with all the changes implemented in gsoc/rewritetrsp branch([#910](https://github.com/pgRouting/pgrouting/pull/910))
   - [x] Update the images to be used in Line Graph documentation([#913](https://github.com/pgRouting/pgrouting/pull/913))
   - [x] Update all the files created with the name and e-mail([#915](https://github.com/pgRouting/pgrouting/pull/915/files))
* _**Aug 7 - Aug 13**_
   - [x] Documentation for `pgr_lineGraph`([#896](https://github.com/pgRouting/pgrouting/pull/896))
     - [x] Fix errors in the documentation([Commit](https://github.com/pgRouting/pgrouting/pull/896/commits/74b14920806fd3e8a23ebe0613e3af7b94503b9c)).
       - [x] Create CMakeLists.txt for images
       - [x] Add lineGraph queries to the queries directory
       - [x] Remove footer
       - [x] Remove handling costs section from the documentation.
       - [x] Add reference to the site from where the images are taken.
     - [x] Fix compilation errors resulted due to images([Commit](https://github.com/pgRouting/pgrouting/pull/896/commits/f04ad870144219d5933b4e0661a54684d0889195)).
     - [x] Add reference to the site from where the images are taken([Commit](https://github.com/pgRouting/pgrouting/pull/896/commits/308c3f0d984b14dc7987cb579d100b7c95dd9685)).
  - [x] Implement a separate function in `pgr_lineGraph` for generating the postgres results([Commit](https://github.com/pgRouting/pgrouting/pull/896/commits/abf78c9750a4483003cd053aef270538f1499c69)).
  - [x] Lint the `pgr_lineGraph` and `dijkstraTRSP` code([Commit](https://github.com/pgRouting/pgrouting/pull/896/commits/9d1b1e8086a58fc93530644f217bb3ea241c27d6)).
  - [x] Add `pgr_lineGraph` to the `proposed.rst`([#899](https://github.com/pgRouting/pgrouting/pull/899)). 
  - [x] Add implementation of transformation of undirected graph to line graph([#901](https://github.com/pgRouting/pgrouting/pull/901))
     - [x] Implementation([Commit](https://github.com/pgRouting/pgrouting/pull/901/commits/58cc9cb8291213cefe73e2f3c155a6aec3ca67aa)).
     - [x] Remove unnecessary sql queries in `pgr_lineGraph`([Commit](https://github.com/pgRouting/pgrouting/pull/901/commits/863198e8b0e97d0041e5137df2e8b2da4d00e98f)).
     - [x] Skip `dijkstraTRSP` compilation and fix travis([Commit](https://github.com/pgRouting/pgrouting/pull/901/commits/64b656140478dbfe98a1514800b4755ce4b5970e)).
* _**July 31 - Aug 6**_
   - [x] Implementation of `pgr_lineGraph`
     - [x] Modify the output table description of lineGraph([Commit](https://github.com/pgRouting/pgrouting/pull/885/commits/fc8a77281201abe00a972edd5dbfc41663f63439)).
     - [x] Fixing a major in Line Graph implementation([Commit](https://github.com/pgRouting/pgrouting/pull/885/commits/2ddc25c6f44e4d7410518f6a910aa29c74808f3c)).
   - [x] Added documentation of `pgr_lineGraph`([Commit](https://github.com/pgRouting/pgrouting/pull/885/commits/ffd07167c3b6938b6e1a28404b16b6de46101448)). 
* _**July 24 - July 30**_
   - [x] Implementation of `pgr_lineGraph`
     - [x] Add cost and reverse_cost to the Line_graph_rt([Commit](https://github.com/pgRouting/pgrouting/pull/885/commits/f4684224eb1c0327da9f01a860db5604e6241118)).
     - [x] Fix the output returned by the `pgr_lineGraph`([Commit](https://github.com/pgRouting/pgrouting/pull/885/commits/4709cf7cf3204c45f468ae5b41cf1cc308d01b48)).
   - [x] Integrating `pgr_lineGraph` with `pgr_dijkstraTRSP`([#885](https://github.com/pgRouting/pgrouting/pull/885)).
     - [x] Create object of `lineGraph` in `pgr_dijkstraTRSP`([Commit](https://github.com/pgRouting/pgrouting/pull/885/commits/847797410beeb5199546fb5085af42e405970eb8)).
     - [x] Remove restricted edges of size `2` from the lineGraph([Commit](https://github.com/pgRouting/pgrouting/pull/885/commits/01e7151de22f04fbda6c836c81fb049f03f681ab)).
 ## Second Evaluation Period
* _**July 17 - July 23**_
   - [x] Implementation of `pgr_lineGraph`([#878](https://github.com/pgRouting/pgrouting/pull/878))
     - [x] Add `insert_edges` function([Commit](https://github.com/pgRouting/pgrouting/pull/878/commits/2459a7e874f09f9884f47e1270b73b29c0436365)).
     - [x] Fixed error arising due to the constructor of `Pgr_lineGraph` class([Commit](https://github.com/pgRouting/pgrouting/pull/878/commits/2459a7e874f09f9884f47e1270b73b29c0436365)).
     - [x] Create `Line_vertex` class([Commit](https://github.com/pgRouting/pgrouting/pull/878/commits/258c38f11903a74db1be10819838e1a9ca7bd7ac)).
     - [x] Add the implementation([Commit](https://github.com/pgRouting/pgrouting/pull/878/commits/86a62d384f2f017e245b7461bf88d3e79b0e2928)).
     - [x] Remove `line_vertex.cpp` and fix the creation of self-edges([Commit](https://github.com/pgRouting/pgrouting/pull/878/commits/e7009ec02dd6baa722c41592783e8fd6e714177e)).
     - [x] Add logic to display the lineGraph([Commit](https://github.com/pgRouting/pgrouting/pull/878/commits/e7009ec02dd6baa722c41592783e8fd6e714177e)).
     - [x] Add implementation of virtual nodes and virtual edges in the lineGraph([Commit](https://github.com/pgRouting/pgrouting/pull/878/commits/ae5426f5c0b5a2b2a42d8a0a8b8de0894ae3997c)).
* _**July 10 - July 16**_
   - [x] Create `pgr_lineGraph`([#876](https://github.com/pgRouting/pgrouting/pull/876))
     - [x] Comment out the tests of dijkstraTRSP resulting in failing of travis([Commit](https://github.com/pgRouting/pgrouting/pull/876/commits/72138d7b3e29b5adc4ef292fa4726be358630a6e)).
     - [x] Generate the code for `pgr_lineGraph` using the template code of `pgr_dijkstra`([Commit](https://github.com/pgRouting/pgrouting/pull/876/commits/6e145970cc15f9e4b59884ac03fafb3da2297350)).
     - [x] Fix compilation problems and remove unnecessary comments([Commit](https://github.com/pgRouting/pgrouting/pull/876/commits/f05b1dd5e836fab78145575f614a2c8cbd89dbe1)).
     - [x] Add `CMakeLists.txt` file in the doc of lineGraph([Commit](https://github.com/pgRouting/pgrouting/pull/876/commits/1f3c7ffcb50e1012ff665147e6e8e768ea022678)).
     - [x] Edit `pg_prove_tests.sh` to run the pgtap tests of `pgr_lineGraph`([Commit](https://github.com/pgRouting/pgrouting/pull/876/commits/85d01fbec85698795d0a9089f24d0778d60361ae)).
     - [x] Remove `lineGraph-compare-dijkstra.sql` from pgtap tests directory([Commit](https://github.com/pgRouting/pgrouting/pull/876/commits/b436ccddc3282cc9538180db06e2f0eeb2eb797f)).
     - [x] Fix tests resulting in error in `lineGraph-innerQuery.sql`([Commit](https://github.com/pgRouting/pgrouting/pull/876/commits/c6d2cbacc689e9bd4b3ab589234de3a43d289020)). 
     - [x] Added accidently deleted file `doc-pgr_lineGraph.queries`([Commit](https://github.com/pgRouting/pgrouting/pull/876/commits/1818655f04417c187d186a4153cd99908afb9c3b)).
     - [x] Create `Line_graph_element_t` structure to store output of Line graph([Commit](https://github.com/pgRouting/pgrouting/pull/876/commits/fb3216896647269c1dd5779b1b7c3337f01eb57c)).
     - [x] Added `Pgr_lineGraph` class by extending `Pgr_base_graph` class([Commit](https://github.com/pgRouting/pgrouting/pull/876/commits/2fe97d5f40ea12a93168183d8daf976c8329d340)).
     - [x] Added logic for graph transformation([Commit](https://github.com/pgRouting/pgrouting/pull/878/commits/4ab6fb12442ee4d2a43af4d855af2c251e565f29)).
* _**July 3 - July 9**_
   - [x] Create pgtap tests([#868](https://github.com/pgRouting/pgrouting/pull/868))
     - [x] Add pgtap test from source 2 to target 8 in the sample graph when turn restriction is from `edge 4 - > edge 7`([Commit](https://github.com/pgRouting/pgrouting/pull/868/commits/bfdc4961dcfdd3243b806bfe49fc8fa857655d00)).
     - [x] Add comments to the sql query as well as indent it.([Commit](https://github.com/pgRouting/pgrouting/pull/868/commits/8e8e645ff68eeec1729814680e037eaebb74ea21)).
     - [x] Add `id = 1` to all the current pgtap queries so that the tests only consider restriction with `id 1` from `edge 4 - > edge 7`([Commit](https://github.com/pgRouting/pgrouting/pull/868/commits/0abe7d925158132da4d3facf362c464368f29eec)).
     - [x] Implement more non-empty pgtap tests and update the sample graph network.([Commit](https://github.com/pgRouting/pgrouting/pull/868/commits/7f50c60163f793edadce1747ed451d3e392d942e)).
     - [x] Add test to compare the result returned by `dijkstra` with that of `dijkstratrsp` from all sources to all targets([Commit](https://github.com/pgRouting/pgrouting/pull/868/commits/b180fb47678128b0c7018ea477519007d198f2d5)).
     - [x] Modify the sql query so as to include the whole graph([Commit](https://github.com/pgRouting/pgrouting/pull/868/commits/8834359b3d1840dd81223b0f6dab0b51a46985a2)).
     - [x] Add `todo_start()` and `todo_end()` to all the newly created pgtap tests([Commit](https://github.com/pgRouting/pgrouting/pull/868/commits/70dc1c74158e3de0adf6397da559eeb22110cbfc)).
   - [x] Update the `gsoc/rewritetrsp` branch with the latest code changes introduced in the `develop` branch([#869](https://github.com/pgRouting/pgrouting/pull/869)).
   - [x] Modify the sample graph after applying the following sql query:- `UPDATE edge_table SET cost = cost + 0.001 * id * id, reverse_cost = reverse_cost + 0.001 * id * id`([Issue](https://github.com/vidhan13j07/pgrouting/issues/14)).
   - [x] Write about `Line Graph Approach` issues([Issue](https://github.com/vidhan13j07/pgrouting/issues/15)).
* _**June 27 - July 2**_
   - [x] Create a `Restriction` class in C++ that will act as a container to store the contents of the `Restrict_t` class.
   - [x] Create `has_restrictions` and `has_a_restriction` functions.
   - [x] Debug the logic implemented to verify the dijkstra solution whether that contains the restricted edges.
   - [x] Create pgtap tests to verify the above logic.
 ## First Evaluation Period
* _**June 20 - June 26**_
   - [x] Create `pgr_dijkstraTRSP.hpp` file([#860](https://github.com/pgRouting/pgrouting/pull/860/files))
     - [x] Create the file `pgr_dijkstraTRSP.hpp` using template `pgr_ksp.hpp`.
     - [x] Modify function and constructor names to suit `dijkstraTRSP`.
     - [x] Comment out unnecessary code.
     - [x] Remove `K` parameter and fix the return type of the function.
     - [x] Remove the irrelavant and commented out code.
     - [x] Pass strict parameter to the function.
     - [x] Convert restriction from pointer array to a C++ vector.
     - [x] Pass restriction parameter to the function.
     - [x] Create private variables such as `m_restriction` and `m_strict`.
     - [x] Fix the function such that it returns the dijkstra result from the source and the destination.
   - [x] Remove unnecessary comments and code from `dijkstraTRSP.c`.
   - [x] Pass restrictions parameter from `dijkstraTRSP.c` to `dijkstraTRSP_driver.h` using `do_pgr_dijkstraTRSP`.([#859](https://github.com/pgRouting/pgrouting/pull/859))
* _**June 13 - June 19**_
   - [x] Add `pgr_dijkstraTRSP` to proposed function list.
   - [x] Created `Restrict_t` container to input data from restriction table.
   - [x] Created `pgr_get_restriction_data` function.
   - [x] Hardcode the sample data into the restrictions array.
   - [x] Create `ANY_INTEGER_ARRAY` column for `restricted_edges` column.
* _**June 6 - June 12**_
   - [x] Move Documentation files([#811](https://github.com/pgRouting/pgrouting/pull/811))
     - [x] Create new branch `test/merge` from `gsoc/rewriteTRSP`
     - [x] Fetch upstream changes and merge to the new branch
     - [x] Create the directory `dijkstraTRSP` inside doc directory
     - [x] Move documentation to new directory -> `mv src/<directory>/doc/*   doc/<directory>`
     - [x] Move query files to the doc/queries directory -> `mv doc/<directory>/*.queries doc/queries`
     - [x] Edit doc/queries/CMakeLists.txt to include `doc-pgr_dijkstraTRSP.queries`
     - [x] Create CMakeLists.txt in doc/<directory> -> `cp doc/allpairs/CMakeLists.txt doc/<directory>`
     - [x] Edit the new CMakeLists.txt file to include dijkstraTRSP documentation file `pgr_dijkstraTRSP.rst`
     - [x] Uncomment the dijkstraTRSP line `new configuration.conf` file 
     - [x] Commit and Push
     - [x] Merge in `gsoc/dijkstraTRSP`
     - [x] Send PR to the `upstream/gsoc/rewriteTRSP`
   - [x] Implement pgtap tests from empty set([#8](https://github.com/vidhan13j07/pgrouting/issues/8))
     - [x] Add tests from an non-existing starting vertex to a non-existing destination in directed graph with and without restriction.
     - [x] Add tests from an non-existing starting vertex to a non-existing destination in undirected graph with and without restriction.
     - [x] Add tests from an existing starting vertex to the same destination in directed graph with and without restriction.
     - [x] Add tests from an existing starting vertex to the same destination in undirected graph with and without restriction.
     - [x] Add tests from an existing starting vertex in one component to an existing destination in another component in directed graph with and without restriction.
     - [x] Add tests from an existing starting vertex in one component to an existing destination in another component in undirected graph with and without restriction.
   - [x] Add strict column in the restrictions table
   - [x] Create an issue in the pgRouting repository for the discussion on the strict parameter([#813](https://github.com/pgRouting/pgrouting/issues/813))
   - [x] Design contents for the restrictions table([#9](https://github.com/vidhan13j07/pgrouting/issues/9)).
     * Serial Id
     * Array of Restricted edges in order
     * Turn Cost
   - [x] Change `restriction` to `restrict` in all the queries.
   - [x] Create `style_dijkstraTRSP` fixing all the errors that arise due to `style_dijkstra` in Travis.
   - [x] Fix `dijkstraTRSP-compare-dijkstra.sql` file for comparison of results with `Dijkstra` in case of no restriction.

* _**May 30 - June 5**_
   - [x] Create database sample data.
   - [x] Generated initial code for `pgr_dijkstraTRSP` using the template `pgr_dijkstra` code.
   - [x] Fix documentation tests.
   - [x] Create .pgpass file.
   - [x] Fix tests resulting in failing of travis and appveyor.
   - [x] Learn to integrate tests using pgtap in pgRouting.
   - [x] Implement automated tests using pgplsql.
   - [x] Look into the turn restriction data of osm.

 ## Bonding Period
* _**May 25 - May 29**_
   - [x] Read tutorial on removing outdated branch in git.
   - [x] Fix appveyor for branch `gsoc/rewritetrsp`([Issue #7](https://github.com/vidhan13j07/pgrouting/issues/7))
   - [x] Complete exercise to learn how to read/fix code.
   - [x] Update branch `gsoc/rewritetrsp` with `develop`.
   - [x] Make `gsoc/rewritetrsp` as the default branch.
   - [x] Understand and play with the template generation code(`tools/template/create.sh`).
   * Watch Videos for better understanding of C++ and STL.
      - [x] https://www.youtube.com/watch?v=1OEu9C51K2A
      - [x] https://www.youtube.com/watch?v=xnqTKD8uD64
      - [x] https://www.youtube.com/watch?v=86xWVb4XIyE

* _**May 18 - May 24**_
   - [x] The file `include/pgr_types.h` has `pgr_path_t` structure that needs to be in a separate file.
   - [x] The structure `pgr_path_t` is not being used anywhere so remove that structure.
   - [x] Create `pgr_vidhanDijkstra` for practice using `mycreate.sh`.
   - [x] Send in a PR to Vicky's fork.
   - [x] Pull changes and Fix conflicts.
   - [x] Fix Appveyor build that is failing.

* _**May 11 - May 17**_
   - [x] Added the project wiki and the github project link on the [OSGeo Wiki Page](https://wiki.osgeo.org/wiki/Google_Summer_of_Code_2017_Accepted).
   - [x] Compiled pgRouting. [Here](https://pastebin.com/qXK8StN1) is the full compilation log.
   - [x] Perform experiment to analyze the difference in time for compilation of the pgRouting Library after adding a blank line in `pgr_contracted_blob` in `pgr_types.h` file.

    **Here is the result that i got:-**
   ```python
    206.20s user 13.22s system 70% cpu 5:11.07 total
    210.77s user 15.15s system 70% cpu 5:18.35 total # After addition of blank line.
   ```
   * Learn the basics of linting. Lint the following files based on the C/C++ standards by Google:-
     - [x] `src/trsp/src/trsp.c`
     - [x] `src/trsp/src/GraphDefinition.cpp`
     - [x] `src/trsp/src/trsp_core.cpp`
     - [x] `src/trsp/src/trsp.h`
     - [x] `src/trsp/src/utils.h`


 * _**May 4 - May 10**_
   - [x] Accept invitation to be part of the pgRouting organization on the github.
   * Set Up a wiki page with the following details:-
     - [x] A brief introduction about your project.
     - [x] Plan for the week.
     - [x] A detailed list of tasks you need to accomplish during the week
     - [x] Links to your weekly reports
   - [x] Create Milestones.
   - [x] Add current issues to the Bonding Period Milestone.
   - [x] Introduced myself and my GSoc project to the OSGeo Community.

 ## Pre Bonding Period

 * _**Study git branching model & commands**_([Issue #4](https://github.com/vidhan13j07/pgrouting/issues/4))

     - Study:-
       - [x] Go through [http://nvie.com/posts/a-successful-git-branching-model/](http://nvie.com/posts/a-successful-git-branching-model/)
       - [x] Go through [https://git-scm.com/doc](https://git-scm.com/doc)

 * _**Get Familiar with C++ and STL**_([Issue #1](https://github.com/vidhan13j07/pgrouting/issues/1))
    
     - Watch Videos related to C++:-
       - [x] https://www.youtube.com/watch?v=eidEEmGLQcU
       - [x] https://www.youtube.com/watch?v=u5senBJUkPc
       - [x] https://www.youtube.com/watch?v=YnWhqhNdYyk

 * _**Get familiar with pgRouting**_([Issue #2](https://github.com/vidhan13j07/pgrouting/issues/2))
     
   - Currently TRSP [compilation](https://travis-ci.org/pgRouting/pgrouting/jobs/201256181#L799) has lots of problems:-
     - Files that start with **/usr/include/postgresql/9.6/server/** are not pgRouting files so they can not be modified.
     - Files that start with **home/travis/build/pgRouting/pgrouting/** belong to pgRouting and they can be modified.
       - [x] Start on develop branch          
       - [x] Choose a compilation warning on a file that belongs to pgRouting          
       - [x] Propose a solution to remove the warning          
       - [x] Submit a pull request to develop.

 * _**Initial Tasks**_([Issue #3](https://github.com/vidhan13j07/pgrouting/issues/3))
     - [x] Fork pgRouting
     - [x] Install Dependencies
     - [x] Build and Compile pgRouting
     - [x] Create an account on [Travis](https://travis-ci.org/)
     - [x] Create an account on [AppVeyor](https://ci.appveyor.com/projects)
     - [x] Read [pgRouting's Developer Documentation](http://docs.pgrouting.org/doxy/2.4/index.html)
     - [x] Read [https://summerofcode.withgoogle.com/terms/student](https://summerofcode.withgoogle.com/terms/student)
     - [x] Read [http://write.flossmanuals.net/gsocstudentguide/what-is-google-summer-of-code/ (http://write.flossmanuals.net/gsocstudentguide/what-is-google-summer-of-code/)
     - [x] Read [https://wiki.osgeo.org/wiki/Google_Summer_of_Code_Recommendations_for_Students] (https://wiki.osgeo.org/wiki/Google_Summer_of_Code_Recommendations_for_Students)
     - [x] Write [Proposal](https://docs.google.com/document/d/1pU6J6nzo33hFUU6w3zT2bJ5DuHC1x6tNeURw0RiejrE/edit?usp=sharing)

# Timeline
  ## Community Bonding Period(May 5 - May 29)
   + Create a wiki page for TODO tasks and weekly reports.
   + Look into the currently implemented code of TRSP.
   + Discuss the design and functionality of pgr_trsp with the mentors.
   + Get familiar with the PgRouting architecture.
   + Go through pgTap for creating unit tests for PostgreSQL.
   + Watch C++ videos for better understanding of C++ and STL.
   + Investigate the handling of costs while conversion of original graph to Line graph.
   + Discuss the design of restriction table with the mentors.

  ## Official Coding Period(May 30 - August 21)
   ### Official Coding Period Phase 1(May 30 - June 26)
***
   * _**Week 1(May 30 - June 5)**_
     + Implement the basic code required for connecting the pgr_dijkstraTRSP function to the postgreSQL.
 
   * _**Week 2(June 6 - June 12)**_
     + Implement the C code that reads and executes the queries from PostgreSQL.
 
   * _**Week 3(June 13 - June 19)**_
     + Design and implement the function that transforms a given graph into its corresponding Line graph.
 
   * _**Week 4(June 20 - June 26)**_
     + Create unit tests to test the transformed Line graph.
     + Implement a testing function that tests the graph transformation.
     + Fix bugs found in the implementation of the above function.
     + Work on the submissions required as part of the first evaluation.
*** 
   ### First evaluation period(June 26 - June 30)
   * Mentors evaluate me and I evaluate the mentors of Coding Period Phase 1.
   * Deliver a working implementation of the transformation function into the Line Graph.
*** 
   ### Official Coding Period Phase 2(June 27 - July 24)
***
   * _**Week 5-6(June 27 - July 10)**_
     + Work on the feedback as provided after the first evaluation.
     + Implement the dijkstra algorithm on the transformed Line Graph where some possibilities can be:-
       - Using the simplified version of pgRouting dijkstra directly.
       - Using boost library’s dijkstra directly.
       - Add additional functionality to the pgRouting simplified dijkstra. 
 
   * _**Week 7-8(July 11 - July 24)**_
     + Implement unit tests to verify the result of the dijkstra algorithm on the transformed Line Graph.
     + Fix bugs found in the implementation of the dijkstra algorithm on the transformed Line graph.
     + Work on the submissions required as part of the second evaluation.
*** 
   ### Second evaluation period(July 24 - July 28)
   * Mentors evaluate me and I evaluate the mentors of coding period phase 2.
   * Deliver a working implementation of the dijkstra on the Line graph.
***
   ### Official Coding Period Phase 3(July 25 - August 21)
***
   * _**Week 9(July 25 - July 31)**_
     + Work on the feedback as provided after the second evaluation.
     + Implement the functionality that extracts the relevant result after applying dijkstra on the transformed Line graph.
 
   * _**Week 10(August 1 - August 7)**_
     + Create tests and rigorously test the above functions and fix bugs if found any.
 
   * _**Week 11(August 8 - August 14)**_
     + Create developer and user documentations.
     + Create documentation tests.
 
   * _**Week 12(August 15 - August 21)**_
     + Work on the final submission report.
     + Prepare for the final delivery.
*** 
   ### Final evaluation period(August 21 - August 29)
   * Wrap up the project and submit final evaluation of my mentors of Coding Period Phase 3.
   * Deliver a working implementation of pgr_dijkstraTRSP.
***
 
**And if time permits, implement:-**
* `pgr_dijkstraTRSP(one to many)`
* `pgr_dijkstraTRSP(many to one)`
* `pgr_dijkstraTRSP(many to many)`

# Meetings
1. [Meeting regarding the administration of code and wiki](https://gitter.im/pgRouting/pgrouting/archives/2017/05/04)_**(May 4)**_
2. [Meeting to perform a guided experiment for understanding good design principles](https://gitter.im/pgRouting/pgrouting/archives/2017/05/12)_**(May 12)**_
3. [Meeting regarding the organization of files in pgRouting](https://gitter.im/pgRouting/pgrouting/archives/2017/05/13)_**(May 13)**_
4. [Tutorial for creating a new function](https://gitter.im/pgRouting/pgrouting/archives/2017/05/19)_**(May 19)**_
5. [Meeting regarding keeping branch up to date](https://gitter.im/pgRouting/pgrouting/archives/2017/05/26)_**(May 26)**_
6. [Meeting regarding the documentation structure](https://gitter.im/pgRouting/pgrouting/archives/2017/06/02)_**(June 2)**_

# Important Links
1. [Issues related to TRSP in PgRouting](https://github.com/pgRouting/pgrouting/issues?utf8=%E2%9C%93&q=is%3Aissue%20label%3ATRSP%20)
2. [https://www.ordnancesurvey.co.uk/business-and-government/help-and-support/products/os-mastermap-highways-network.html](https://www.ordnancesurvey.co.uk/business-and-government/help-and-support/products/os-mastermap-highways-network.html)
3. [https://www.ordnancesurvey.co.uk/docs/technical-specifications/os-mastermap-highways-network-routing-and-asset-management-technical-specification.pdf](https://www.ordnancesurvey.co.uk/docs/technical-specifications/os-mastermap-highways-network-routing-and-asset-management-technical-specification.pdf)
4. [Git Tutorials](https://github.com/vidhan13j07/pgrouting/issues/4)
5. [C++ Tutorials](https://github.com/vidhan13j07/pgrouting/issues/1)
6. [C++ coding style standard](https://google.github.io/styleguide/cppguide.html)
7. [Git cleanup outdated branch tutorial](http://railsware.com/blog/2014/08/11/git-housekeeping-tutorial-clean-up-outdated-branches-in-local-and-remote-repositories/)

# References
1. "Shortest path problem - Wikipedia." https://en.wikipedia.org/wiki/Shortest_path_problem.
2. "Dijkstra's algorithm - Wikipedia." https://en.wikipedia.org/wiki/Dijkstra%27s_algorithm.
3. "Line graph - Wikipedia." https://en.wikipedia.org/wiki/Line_graph
4. "Turns in the network dataset—Help | ArcGIS Desktop." http://desktop.arcgis.com/en/arcmap/latest/extensions/network-analyst/turns-in-the-network-dataset.htm.
5. "Is there a way to add turn restrictions in A* and ... - GIS StackExchange.", http://gis.stackexchange.com/questions/16411/is-there-a-way-to-add-turn-restrictions-in-a-and-dijkstra. 
6. "pgr_trsp - Turn Restriction Shortest Path (TRSP) — pgRouting Manual ....", http://docs.pgrouting.org/latest/en/pgr_trsp.html.
7. "pgr_dijkstra — pgRouting Manual (2.4).", http://docs.pgrouting.org/latest/en/pgr_dijkstra.html.
8. "Modeling Costs of Turns in Route Planning." http://geo.fsv.cvut.cz/gdata/2013/pin2/d/dokumentace/line_graph_teorie.pdf.
9. "Notes on pgr_trsp (2.3.2 release) · pgRouting/pgrouting Wiki · GitHub.", https://github.com/pgRouting/pgrouting/wiki/Notes-on-pgr_trsp--(2.3.2-release).
10. "Efficient Routing in Road Networks with Turn Costs - KIT." https://algo2.iti.kit.edu/1862.php.
11. "Route Planning in Road Networks with Turn Costs." http://lekv.de/pub/lv-turns-2008.pdf.
12. "Routino : Algorithm." https://www.routino.org/documentation/algorithm.html.
13. "Combining turning point detection and Dijkstra's ... - SAGE Journals.", http://journals.sagepub.com/doi/full/10.1177/1687814016683353.
14. "Graph Indexing of Road Networks for Shortest ... - VLDB Endowment." http://www.vldb.org/pvldb/vol4/p69-rice.pdf.
15. "MODELLING TURNING RESTRICTIONS IN TRAFFIC ... - isprs." http://www.isprs.org/proceedings/XXXIV/part4/pdfpapers/410.pdf.
16. "Smart Directions Powered by OSRM's Enhanced Graph Model | Mapbox.", https://www.mapbox.com/blog/smart-directions-with-osrm-graph-model/.
17. "Route Planning in Road Networks with Turn Costs" http://algo2.iti.kit.edu/documents/routeplanning/volker_sa.pdf