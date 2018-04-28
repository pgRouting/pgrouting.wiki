# Table of Contents
 * [Proposal](#proposal)
     * [Brief Description](#brief-description)
     * [State of the project before GSoC](#state-of-the-project-before-gsoc)
     * [Proposal pdf](#proposal-pdf)
     * [Slides](#slides)
 * [Branch](#branch)
 * [Reports](#reports)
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

# Branch

[https://github.com/pgRouting/pgrouting/tree/gsoc/ch_postman](https://github.com/pgRouting/pgrouting/tree/gsoc/ch_postman)

# Reports

 ## Bonding
  
 ### Hand written copy of OSGeo mail
  Link to the mail: [https://lists.osgeo.org/pipermail/soc/2018-April/003963.html](https://lists.osgeo.org/pipermail/soc/2018-April/003963.html)  
  Pictures:
  

# References
* “Route inspection problem - Wikipedia” https://en.wikipedia.org/wiki/Route_inspection_problem
* “Minimum-cost flow problem - Wikipedia” https://en.wikipedia.org/wiki/Minimum-cost_flow_problem
* “Minimum Cost Flows | Optimization | Google Developers” https://developers.google.com/optimization/flow/mincostflow
* “Efficient Algorithms for Finding Maximum Matching in Graphs” http://www.cs.kent.edu/~dragan/GraphAn/p23-galil.pdf
* “The Chinese Postman Problem” http://staff.ustc.edu.cn/~xujm/Graph16.pdf
* “Route Inspection (Chinese postman problem)” http://www.ucl.ac.uk/~ucahbtw/docs/d1lesson3/route_inspection_notes.pdf
* “Chinese postman problem” http://www.suffolkmaths.co.uk/pages/Maths%20Projects/Projects/Topology%20and%20Graph%20Theory/Chinese%20Postman%20Problem.pdf
* “successive_shortest_path_nonnegative_weights” http://www.boost.org/doc/libs/1_66_0/libs/graph/doc/successive_shortest_path_nonnegative_weights.html
