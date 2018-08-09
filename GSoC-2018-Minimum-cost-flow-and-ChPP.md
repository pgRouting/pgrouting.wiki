# Table of Contents
 * [Proposal](#proposal)
     * [Brief Description](#brief-description)
     * [State of the project before GSoC](#state-of-the-project-before-gsoc)
     * [Proposal pdf](#proposal-pdf)
 * [Tag](#tag)
 * [Slide](#slide)
 * [Timeline](#timeline)
   * [Community Bonding Period (April 23 to May 13, 2018)](#community-bonding-period-april-23-to-may-13-2018)
   * [Official Coding Period Phase 1 (May 14 to June 10, 2018)](#official-coding-period-phase-1-may-14-to-june-10-2018)
     * [Week 1 (May 14 to May 20, 2018)](#week-1-may-14-to-may-20-2018)
     * [Week 2 (May 21 to May 27, 2018)](#week-2-may-21-to-may-27-2018)
     * [Week 3 (May 28 to June 3, 2018)](#week-3-may-28-to-june-3-2018)
     * [Week 4 (June 4 to June 10, 2018)](#week-4-june-4-to-june-10-2018)
   * [First evaluation period (June 11 to June 15, 2018)](#first-evaluation-period-june-11-to-june-15-2018)
   * [Official Coding Period Phase 2 (June 11 to July 8, 2018)](#official-coding-period-phase-2-june-11-to-july-8-2018)
     * [Week 5 (June 11 to June 17, 2018)](#week-5-june-11-to-june-17-2018)
     * [Week 6 to 8 (June 18 to July 8, 2018)](#week-6-to-8-june-18-to-july-8-2018)
   * [Second evaluation period (July 9 to July 13, 2018)](#second-evaluation-period-july-9-to-july-13-2018)
   * [Official Coding Period Phase 3 (July 9 to August 5, 2018)](#official-coding-period-phase-3-july-9-to-august-5-2018)
     * [Week 9 to 10 (July 9 to July 22, 2018)](#week-9-to-10-july-9-to-july-22-2018)
     * [Week 11 (July 23 to July 29, 2018)](#week-11-july-23-to-july-29-2018)
     * [Week 12 (July 30 to August 5, 2018)](#week-12-july-30-to-august-5-2018)
   * [Final evaluation period (August 6 to August 14, 2018)](#final-evaluation-period-august-6-to-august-14-2018)
 * [Reports](#reports)
   * [Week 12](#week-12)
     * [Prepare for final delivery](#prepare-for-final-delivery)
   * [Week 11](#week-11)
     * [Documentation for directedChPP](#documentation-for-directedchpp)
   * [Week 10](#week-10)
     * [Tests for pgr_directedChPP](#tests-for-pgr_directedchpp)
   * [Week 9](#week-9)
     * [Fix bugs and improve code](#fix-bugs-and-improve-code)
   * [Week 8](#week-8)
     * [Implementation of pgr_directedChPP](#implementation-of-pgr_directedchpp)
   * [Week 7](#week-7)
     * [Implementation of pgr_directedChPP_Cost](#implementation-of-pgr_directedchpp_cost)
   * [Week 6](#week-6)
     * [Get ready for full implementation of pgr_directedChPP](#get-ready-for-full-implementation-of-pgr_directedchpp)
   * [Week 5](#week-5)
     * [Basic code for directed ChPP implementation](#basic-code-for-directed-chpp-implementation)
   * [Week 4](#week-4)
     * [pgTAP tests for new functions](#pgtap-tests-for-new-functions)
   * [Week 3](#week-3)
     * [Improve and fix](#improve-and-fix)
     * [Documentation tests](#documentation-tests)
     * [Documentation](#documentation)
   * [Week 2](#week-2)
     * [Full implementation of pgr_minCostMaxFlow](#full-implementation-of-pgr_mincostmaxflow)
   * [Week 1](#week-1)
     * [Fix components license](#fix-components-license)
     * [Implememt pgr_minCostMaxFlow basic code](#implememt-pgr_mincostmaxflow-basic-code)
   * [Bonding](#bonding)
     * [Hand written copy of OSGeo mail](#hand-written-copy-of-osgeo-mail)
 * [References](#references)

# Proposal

## Brief Description

Minimum-cost flow problem is an extension of maximum flow problem with an added cost (per unit flow) for each edge.   The Chinese Postman Problem (ChPP) in a directed graph can be solved by Minimum-cost flow algorithm.  
This project is proposing to add Minimum-cost flow algorithm and directed ChPP algorithms to pgRouting during GSoC 2018.

## State of the project before GSoC

Previously there is no functionality which calculates Minimum-cost flow or ChPP in the library.

## Proposal pdf

[Project proposal](https://drive.google.com/open?id=1jShd4t3bqUfQhgWIbv8HLm9xYewZt4gRA_Ox47H1GuQ)

# Tag

[https://github.com/pgRouting/pgrouting/tree/gsoc2018-XJTUmg-lw](https://github.com/pgRouting/pgrouting/tree/gsoc2018-XJTUmg-lw)

# Slide

[https://docs.google.com/presentation/d/1WsnhuOhcsl_SADo3AO8VFO3hIAXuLxIHhrGsAMDfOKY/edit?usp=sharing](https://docs.google.com/presentation/d/1WsnhuOhcsl_SADo3AO8VFO3hIAXuLxIHhrGsAMDfOKY/edit?usp=sharing)

# Timeline

 ## Community Bonding Period (April 23 to May 13, 2018)
  - [x] Read and understand the BGL docs
  - [x] Read more about directed ChPP.
  - [x] Prepare the wiki page (TODO lists and weekly reports).
  - [x] Discuss the design of function signatures with mentors.
  - [x] Write an introductory email to our SOC mailing list and to your community dev mailing list, detailing your project and asking for feedback. Also include information about your wiki page, public repository and any other way the community can follow updates for your project, like a blog, a Twitter account, etc...
  - [x] Add the links to your wiki page and public repository in the accepted students wiki page.
  - [x] Now it's a good time to study again Google's GSoC students guide and OSGeo's specific instructions, they contain useful advices from past years.
  - [x] Public interaction is important -- it is a key principle of open source -- work happens where everyone can see it.

 ## Official Coding Period Phase 1 (May 14 to June 10, 2018)
  
  ### Week 1 (May 14 to May 20, 2018)
   - [x] Prepare basic code and test framework for Minimum-cost flow implementation.
   - [x] Analyze whether the current sample data is good for testing and documenting the functions. If not, create new sample data for these functions.
  
  ### Week 2 (May 21 to May 27, 2018)
   - [x] Implement Minimum-cost flow algorithm by the BGL.
   - [x] If needed, copy the needed BGL header file to pgRouting.
  
  ### Week 3 (May 28 to June 3, 2018)
   - [x] Write full documentation for Minimum-cost flow implementation.
  
  ### Week 4 (June 4 to June 10, 2018)
   - [x] Create unit tests and documentation tests for Minimum-cost flow implementation.
 
 ## First evaluation period (June 11 to June 15, 2018)
  - [x] Mentors evaluate me and I evaluate mentors of official coding period phase 1.
  - [x] Deliver Minimum-cost flow implementation.
  - [x] Deliver full documentation and tests for Minimum-cost flow implementation.
 
 ## Official Coding Period Phase 2 (June 11 to July 8, 2018)
  
  ### Week 5 (June 11 to June 17, 2018)
   - [x] Prepare basic code and test framework for directed ChPP implementation.
  
  ### Week 6 to 8 (June 18 to July 8, 2018)
   - [x] Implement pgr_directedChPP.
 
 ## Second evaluation period (July 9 to July 13, 2018)
  - [x] Mentors evaluate me and I evaluate mentors of officail coding period phase 2.
  - [x] Deliver the directed ChPP implementation.
 
 ## Official Coding Period Phase 3 (July 9 to August 5, 2018)
  
  ### Week 9 to 10 (July 9 to July 22, 2018)
   - [x] Create documentation for the directed ChPP implementation.
   - [x] Create unit tests and documentation tests for the directed ChPP implementation.

  ### Week 11 (July 23 to July 29, 2018)
   - [x] Fix bugs and documentation details.
   - [x] If time permits, implement pgr_directedChPP_Cost. 
  
  ### Week 12 (July 30 to August 5, 2018)
   - [x] Prepare for final delivery.
 
 ## Final evaluation period (August 6 to August 14, 2018)
  - [x] Wrap up my projects and submit final evaluation of my mentors.

# Reports
 ## Week 12
  Report Mail: [https://lists.osgeo.org/pipermail/pgrouting-dev/2018-August/001912.html](https://lists.osgeo.org/pipermail/pgrouting-dev/2018-August/001912.html)  
  PR: [https://github.com/pgRouting/pgrouting/pull/1077](https://github.com/pgRouting/pgrouting/pull/1077)
  ### Prepare for final delivery
   - [x] Double confirm that everything are goes well.
   - [x] Fix documentation.
   - [x] Write a google presentation about this project.
   - [x] Merge my branch to develop.
   - [x] Make this project compiled with C++7.

 ## Week 11
  Report Mail: [https://lists.osgeo.org/pipermail/pgrouting-dev/2018-July/001907.html](https://lists.osgeo.org/pipermail/pgrouting-dev/2018-July/001907.html)  
  PR: [https://github.com/pgRouting/pgrouting/pull/1072](https://github.com/pgRouting/pgrouting/pull/1072)
  ### Documentation for directedChPP
   - [x] Family page.
   - [x] pgr_directedChPP page.
   - [x] pgr_directedChPP_Cost page.

 ## Week 10
  Report Mail: [https://lists.osgeo.org/pipermail/pgrouting-dev/2018-July/001901.html](https://lists.osgeo.org/pipermail/pgrouting-dev/2018-July/001901.html)  
  PR: [https://github.com/pgRouting/pgrouting/pull/1067](https://github.com/pgRouting/pgrouting/pull/1067)  
  ### Tests for pgr_directedChPP
   - [x] Documentation tests.
   - [x] pgTAP tests.

 ## Week 9
  Report Mail: [https://lists.osgeo.org/pipermail/pgrouting-dev/2018-July/001898.html](https://lists.osgeo.org/pipermail/pgrouting-dev/2018-July/001898.html)   
  PR: [https://github.com/pgRouting/pgrouting/pull/1065](https://github.com/pgRouting/pgrouting/pull/1065)
  ### Fix bugs and improve code
   - [x] Fixed compile errors.
   - [x] Fixed ```edge_id``` issue.
   - [x] Fixed issue when the graph is not connected.

 ## Week 8
  Report Mail:  
  PR: [https://github.com/pgRouting/pgrouting/pull/1059](https://github.com/pgRouting/pgrouting/pull/1059)  
  ### Implementation of pgr_directedChPP
   - [x] Implement Fleury algorithm.
   - [x] Fix bugs.
   - [x] basic tests.

 ## Week 7
  Report Mail: [https://lists.osgeo.org/pipermail/pgrouting-dev/2018-June/001892.html](https://lists.osgeo.org/pipermail/pgrouting-dev/2018-June/001892.html)
  PR: [https://github.com/pgRouting/pgrouting/pull/1052](https://github.com/pgRouting/pgrouting/pull/1052)
  ### Implementation of pgr_directedChPP_Cost
   - [x] Implement ```.hpp``` fiile.
   - [x] Fixed compiled errors.
   - [x] Fixed runtime errors.

 ## Week 6
  Report Mail: [https://lists.osgeo.org/pipermail/pgrouting-dev/2018-June/001889.html](https://lists.osgeo.org/pipermail/pgrouting-dev/2018-June/001889.html) 
  PR: [https://github.com/pgRouting/pgrouting/pull/1048](https://github.com/pgRouting/pgrouting/pull/1048)
  ### Get ready for full implementation of pgr_directedChPP
   - [x] ```directedChPP.c```
   - [x] ```directedChPP_driver.cpp```
   - [x] ```directedChPP_driver.h```
   - [x] ```.sql``` files.

 ## Week 5
  Report Mail: [https://lists.osgeo.org/pipermail/pgrouting-dev/2018-June/001886.html](https://lists.osgeo.org/pipermail/pgrouting-dev/2018-June/001886.html)  
  PR: [https://github.com/pgRouting/pgrouting/pull/1045](https://github.com/pgRouting/pgrouting/pull/1045)
  ### Basic code for directed ChPP implementation
   - [x] ```directedChPP.c```
   - [x] ```directedChPP_driver.cpp```
   - [x] ```.hpp``` & ```_driver.h```
   - [x] ```.sql```

 ## Week 4
  Report Mail: [https://lists.osgeo.org/pipermail/pgrouting-dev/2018-June/001882.html](https://lists.osgeo.org/pipermail/pgrouting-dev/2018-June/001882.html)  
  PR: [https://github.com/pgRouting/pgrouting/pull/1040](https://github.com/pgRouting/pgrouting/pull/1040)
  - [x] Fixed SQL.
  - [x] Fixed Documentation.
  ### pgTAP tests for new functions
   - [x] ```pgr_minCostMaxFlow``` types check.
   - [x] ```pgr_minCostMaxFlow_Cost``` types check.
   - [x] InnerQuery for both functions.

 ## Week 3
  Report Mail: [https://lists.osgeo.org/pipermail/pgrouting-dev/2018-June/001878.html](https://lists.osgeo.org/pipermail/pgrouting-dev/2018-June/001878.html)  
  PR: [https://github.com/pgRouting/pgrouting/pull/1037](https://github.com/pgRouting/pgrouting/pull/1037)
  ### Improve and fix
   - [x] Fix bugs in the graph generation part.
   - [x] Fix warnings.
   - [x] Lint the code.
  ### Documentation Tests
   - [x] ```pgr_minCostMaxFlow```
   - [x] ```pgr_mimCostMaxFlow_Cost```
   - [x] Create queries.

  ### Documentation
   - [x] Cost flow family.
   - [x] ```pgr_minCostMaxFlow```
   - [x] ```pgr_mimCostMaxFlow_Cost```

 ## Week 2
  Report Mail: [https://lists.osgeo.org/pipermail/pgrouting-dev/2018-May/001874.html](https://lists.osgeo.org/pipermail/pgrouting-dev/2018-May/001874.html)
  ### Full implementation of pgr_minCostMaxFlow
   PR: [https://github.com/pgRouting/pgrouting/pull/1032](https://github.com/pgRouting/pgrouting/pull/1032)
   - [x] Create ```pgr_costFlowGraph.hpp``` file.
   - [x] Create ```pgr_minCostMaxFlow.hpp``` file.
   - [x] Change ```id``` to ```edge_id``` in ```pgr_costFlow_t```.
   - [x] One to one version.
   - [x] One to many version.
   - [x] Many to one version.

 ## Week 1
  Report Mail: [https://lists.osgeo.org/pipermail/pgrouting-dev/2018-May/001872.html](https://lists.osgeo.org/pipermail/pgrouting-dev/2018-May/001872.html)
  ### Fix components license
   PR: [https://github.com/pgRouting/pgrouting/pull/1028](https://github.com/pgRouting/pgrouting/pull/1028)
   - Change developers name & email address.

  ### Implememt pgr_minCostMaxFlow basic code
   PR: [https://github.com/pgRouting/pgrouting/pull/1022](https://github.com/pgRouting/pgrouting/pull/1022)
   - [x] Create ```minCostMaxFlow.c``` & ```minCostMaxFlow_driver.cpp``` files.
   - [x] Create ```minCostMaxFlow_driver.h``` file.
   - [x] Create ```pgr_costFlow_t.h``` file in ```c_types```.
   - [x] Extend ```pgr_flow_t``` (```cost``` and ```reverse_cost```).
   - [x] Create sql files.

 ## Bonding
  Report Mail: [https://lists.osgeo.org/pipermail/pgrouting-dev/2018-May/001870.html](https://lists.osgeo.org/pipermail/pgrouting-dev/2018-May/001870.html)
  ### Hand written copy of OSGeo mail
   - issue: [https://github.com/XJTUmg/pgrouting/issues/14](https://github.com/XJTUmg/pgrouting/issues/14)

# References
* “Route inspection problem - Wikipedia” https://en.wikipedia.org/wiki/Route_inspection_problem
* “Minimum-cost flow problem - Wikipedia” https://en.wikipedia.org/wiki/Minimum-cost_flow_problem
* “Minimum Cost Flows | Optimization | Google Developers” https://developers.google.com/optimization/flow/mincostflow
* “Efficient Algorithms for Finding Maximum Matching in Graphs” http://www.cs.kent.edu/~dragan/GraphAn/p23-galil.pdf
* “The Chinese Postman Problem” http://staff.ustc.edu.cn/~xujm/Graph16.pdf
* “Route Inspection (Chinese postman problem)” http://www.ucl.ac.uk/~ucahbtw/docs/d1lesson3/route_inspection_notes.pdf
* “Chinese postman problem” http://www.suffolkmaths.co.uk/pages/Maths%20Projects/Projects/Topology%20and%20Graph%20Theory/Chinese%20Postman%20Problem.pdf
* “successive_shortest_path_nonnegative_weights” http://www.boost.org/doc/libs/1_66_0/libs/graph/doc/successive_shortest_path_nonnegative_weights.html