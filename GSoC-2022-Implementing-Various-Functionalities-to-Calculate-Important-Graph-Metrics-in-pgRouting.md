Table of Contents
=================

   * [Proposal](#proposal)
      * [Brief Description](#brief-description)
      * [State of the Project Before GSoC](#state-of-the-project-before-gsoc)
      * [Benefits to the Community](#benefits-to-the-community)
      * [Deliverables](#deliverables)
      * [Detailed Proposal](#detailed-proposal)
   * [Participants](#participants)
   * [Timeline](#timeline)
      * [Community Bonding Period (May 20th - June 12th)](#community-bonding-period-may-20th---june-12th)
      * [First Coding Period (June 13th - July 25th)](#first-coding-period-june-13th---july-25th)
         * [Week 1 (June 13th - June 19th)](#week-1-june-13th---june-19th)
         * [Week 2 (June 20th - June 26th)](#week-2-june-20th---june-26th)
         * [Week 3 (June 27th - July 03rd)](#week-3-june-27th---july-03rd)
         * [Week 4 (July 04th - July 10th)](#week-4-july-04th---july-10th)
         * [Week 5 (July 11th - July 17th)](#week-5-july-11th---july-17th)
         * [Week 6 (July 18th - July 24th)](#week-6-july-18th---july-24th)
      * [Second Coding Period (July 25th - September 04th)](#second-coding-period-july-25th---september-04th)
         * [Week 7 (July 25th - August 01st)](#week-7-july-25th---august-01st)
         * [Week 8 (August 02nd - August 08th)](#week-8-august-02nd---august-08th)
         * [Week 9 (August 09th - August 15th)](#week-9-august-09th---august-15th)
         * [Week 10 (August 16th - August 22nd)](#week-10-august-16th---august-22nd)
         * [Week 11 (August 23rd - August 29th)](#week-11-august-23rd---august-29th)
         * [Week 12 (August 30th - September 04th)](#week-12-august-30th---september-04th)
   * [Log of Pull Requests](#log-of-pull-requests)
   * [Slides](#slides)
   * [Final Report](#final-report)
   * [Weekly Reports](#weekly-reports)
      * [Community Bonding Period (May 20th - June 12th)](#community-bonding-period-may-20th---june-12th)
         * [Tasks](#tasks)
      * [Meeting Discussions](#meeting-discussions)
      * [Pre-Bonding Period (March 07th - April 19th)](#pre-bonding-period-march-07th---april-19th)
   * [References](#references)

# Proposal

## Brief Description

This project will be focusing on implementing various functionalities in pgRouting that can be used to calculate important graph metrics related to betweenness centrality and graph bandwidth. Functionalities to calculate these graph metrics would be implemented in pgRouting using Boost Graph Library. These functionalities include calculating vertex betweenness centrality, edge betweenness centrality, and ith-bandwidth of each vertex in the graph using pgRouting. Further, the extension of this project that is out of the scope of GSoC, includes adding a few minor functionalities associated closely with the project including calculating central point dominance and bandwidth of the graph using pgRouting.

## State of the Project Before GSoC

pgRouting currently does not have any of the released, proposed, or experimental functions based on BGL algorithms from the family of Graph Metrics implemented in it.

## Benefits to the Community

- Initial focus of pgRouting during its course of development was to extend the functionality of PostGIS/PostgreSQL-based geospatial databases by providing geospatial routing functionality. Though it is still primarily used for the same purpose it was intended to, during the later course of its development, pgRouting has evolved as an omnipotent tool to deal with generic graph structures present in these types of databases.

- It is quite surprising that despite being a powerful tool to study graph structures pgRouting still lacks any functionality to calculate important graph metrics which are essential to understand various important underlying properties of graphs.

- This project aims to extend the functionalities of pgRouting by adding different features in it using various Boost Graph Library algorithms to calculate important graph metrics.

- These functionalities have various applications that span multiple domains. Applications of these functionalities are discussed at great length in the later sections of the proposal.

- Prominent open-source network analysis libraries such as NetworkX which is the most widely used Python library for network analysis and Graph-tool which is another python library based on the boost graph library itself, incorporate the complete concept of betweenness centrality in them. Neo4j, which is another less prominent graph analysis tool, has the concept of betweenness centrality partially incorporated in it. Graph-tool also has the function to calculate central point dominance. Using the BGL algorithm to calculate betweenness centrality of different vertices, edges, and related graph metrics, I would be incorporating all of these functionalities into pgRouting thus making it a better tool for network analysis.

- Though NetworkX has a reverse Cuthill-Mckee algorithm implemented in it, except for this one, none of the prominent graph analysis tools has functionalities that are directly related to the concepts of graph bandwidth. Implementing functionalities to calculate the bandwidth of the graph and the ith-bandwidth of different vertices, would make pgRouting one of the very few graph analysis tools to have these functionalities implemented in its core.

- Implementing different functionalities in pgRouting using these algorithms would motivate the implementation of numerous other functionalities based on other similar algorithms from Boost Graph Library and Parallel Boost Graph Library thus contributing further to the growth of pgRouting as an effective graph and network analysis tool.


## Deliverables

First part of the deliverables includes the functions that would be implemented using the BGL algorithms that can be used to calculate the betweenness centrality of different vertices, edges, and related graph metrics. This includes:
- ``pgr_vertexBetweennessCentrality()``.
- ``pgr_edgeBetweennessCentrality()``.

Second part of the deliverables includes the functions that would be implemented using the BGL algorithm that can be used to calculate bandwidth of graphs and ith-bandwidth of different vertices. This includes:
- ``pgr_ithBandwidth()``.

Above listed functions would be delivered with proper documentation for users and developers along with the test cases.

## Detailed Proposal 

[Original Docs of the Detailed Proposal](https://docs.google.com/document/d/1l8kEp_DSUA5g0pn-H14zxf8psc_wyo8H1VmgtkoPUfk/edit)

## Participants

| Title | GitHub Handle | Name |
| ----- | ------------- | ---- |
| 1st Mentor | [@cvvergara](https://github.com/cvvergara) | Vicky Vergara |
| 2nd Mentor | [@krashish8](https://github.com/krashish8) | Ashish Kumar |
| Mentee | [@sbdtu5498](https://github.com/sbdtu5498) | Sanskar Bhushan |

# Timeline

## Community Bonding Period (May 20th - June 12th)

- Set up the development environment.
- Interact with mentors, introduce myself to the community, and actively get involved in the discussion.
- Get familiar with pgRouting’s development style. Understand expected programming, documentation, and testing standards set by pgRouting.
- Set up the wiki page to keep track of weekly progress.
- Develop a better understanding of PostgreSQL, PostGIS, Pl/pgSQL, and how they interact with pgRouting.
- Learn to create unit tests using pgTap.
- Implement simple dummy functions to understand pgRouting better.

## First Coding Period (June 13th - July 25th)

### Week 1 (June 13th - June 19th)

- Add the src files of all the functions that would be implemented during the GSoC period.

#### Work Done This Week

- Added my name to the contributors' list in the pgRouting Introduction doc
- Added src/metrics/edgeBetweennessCentrality.c
- Added src/metrics/edgeBetweennessCentrality_driver.cpp
- Added src/metrics/ithBandwidth.c
- Added src/metrics/ithBandwidth_driver.cpp
- Added src/metrics/vertexBetweennessCentrality.c
- Added src/metrics/vertexBetweennessCentrality_driver.cpp

### Week 2 (June 20th - June 26th)

- Add SQL files of all the functions that would be implemented during the GSoC period.

#### Work Done This Week

- added CMakeList.txt for the metrics directory in the SQL folder.
- added _edgeBetweennessCentrality.sql
- added edgeBetweennessCentrality.sql
- added _ithBandwidth.sql
- added ithBandwidth.sql
- added _vertexBetweennessCentrality.sql
- added vertexBetweennessCentrality.sql

### Week 3 (June 27th - July 03rd)

- Create the necessary class wrappers for the Boost function.
- Process data with Boost functions.
- Transform results into C containers suitable for passing in PostgreSQL.

### Week 4 (July 04th - July 10th)

- Prepare user documentation.
- Create suitable queries using sample data from pgRouting documentation.

### Week 5 (July 11th - July 17th)

- Start developing ``pgr_edgeBetweennessCentrality()`` and ``pgr_ithBandwidth()`` functions.
- Create a basic skeleton for the implementation of the above-given function in C, C++, and SQL.

### Week 6 (July 18th - July 24th)

- Read data from PostgreSQL.
- Transform data into C++ containers suitable to be used with Boost Graph Library.
- Create first term report.

## Second Coding Period (July 25th - September 04th)

### Week 7 (July 25th - August 01st)

- Create the necessary class wrappers for the Boost function.
- Process data with Boost function.
- Transform results into C containers suitable for passing in PostgreSQL.

### Week 8 (August 02nd - August 08th)

- Prepare user documentation.
- Create suitable queries using sample data from pgRouting documentation.

### Week 9 (August 09th - August 15th)

- Create tests for the first group of functions.
- Work on the feedback provided from the first evaluation.
- Basic implementation of the function.
- Basic testing.

### Week 10 (August 16th - August 22nd)

- Create tests for the second group of functions.
- Work on the feedback provided from the second evaluation.
- Basic implementation of the function.
- Basic testing.

### Week 11 (August 23rd - August 29th)

- Integrate to the [develop branch](https://github.com/pgRouting/GSoC-pgRouting/tree/develop) in the main repository.

### Week 12 (August 30th - September 04th)

- Preparation of final report.

# Log of Pull Requests

| Pull Request | Description | Date | Status |
| ------------ | ----------- | ---- | ------ |
| [#217](https://github.com/pgRouting/GSoC-pgRouting/pull/217) | GSoC-2022 Week-1 | June 19th, 2022 | Merged |
| [#221](https://github.com/pgRouting/GSoC-pgRouting/pull/221) | GSoC-2022 Week-2 | June 27th, 2022 | Merged |

# Slides

# Final Report

- Will be added at the end of the second coding period.

# Weekly Reports

- To be added during the coding period

## Community Bonding Period (May 20th - June 12th)

### Tasks

- [x] Request writing access to the OSGeo wiki, for editing all info related to my project.
- [x] Set up the development environment.
- [x] Interact with mentors, introduce myself to the community, and actively get involved in the discussion.
- [x] Set up a wiki page to keep track of weekly progress.
- [x] Add a wiki link to OSGeo's accepted student's wiki page.
- [x] Studied GSoC students guide and the OSGeo recommendations for students.
- [x] Introduce myself and my project on OSGeo's SOC and pgrouting-dev mailing list.
- [x] Get familiar with pgRouting’s development style. Understand expected coding, documentation, and testing standards set by pgRouting.
- [x] Develop a better understanding of PostgreSQL, PostGIS, Pl/pgSQL, and how they interact with pgRouting.
- [x] Learn to create unit tests using pgTAP.
- [x] Created a public repository [`GSoC-pgRouting`](https://github.com/sbdtu5498/GSoC-pgRouting) where all my works are reflected in the GSoC period.
- [x] Learned how and where to create Pull Request, merge and how to commit, etc.
- [x] Created a new branch named [`to be made`] in the GSoC-pgRouting repository, where I will be merging all the Pull Requests.

## Meeting Discussions

1. **June 3rd**
     - Introduction meeting with the mentors.
     - Basic Repository preparation of pgRouting.
     - Understood the files and structures of functions.

## Pre-Bonding Period (March 07th - April 19th)

- [Proposal Mail](https://lists.osgeo.org/pipermail/pgrouting-dev/2022-June/002255.html)
- [Task 1: Intent of application](https://github.com/pgRouting/GSoC-pgRouting/issues/204)
- [Task 2: Experience with GitHub & Git](https://github.com/sbdtu5498/GSoC-pgRouting/issues/1)
- [Task 3: Build locally pgRouting](https://github.com/sbdtu5498/GSoC-pgRouting/issues/3)
- [Task 4: Get familiar with C++](https://github.com/sbdtu5498/GSoC-pgRouting/issues/4)
- [Task 5: Get familiar with pgRouting](https://github.com/sbdtu5498/GSoC-pgRouting/issues/5)

# References

- Graph Algorithms. Practical Examples in Apache Spark & Neo4j, an O’Reilly book by Mark Needham and Amy E. Hodler.
- Traffic and Granular Flow ’13, a Springer book, edited by Mohcine Chraibi, Maik Boltes, Andreas Schadschneider and Armin Seyfried.	
- Practical Data Science Cookbook. Second Edition. Practical recipes on data pre-processing, analysis and visualization using R and Python, a Packt book by Prabhanjan Tattar, Tony Ojeda, Sean Patrick Murphy, Benjamin Bengfort and Abhijit Dasgupta.                                                                 	
- [Measuring Node Centrality in Lightning Network](https://medium.com/@jungly/measuring-node-centrality-in-lightning-network-8102a59999f0), a Medium article by Kulpreet Singh.	
- Handbook of Graph Theory. Second Edition, a CRC Press book, edited by Jonathan L. Gross, Jay Yellen and Ping Zhang.
- Graph Theory and Its Applications. Second Edition, a CRC Press book by Jonathan L. Gross and Jay Yellen.		
- Street Centrality and the Location of Economic Activities in Barcelona, a Urban Studies article by Sergio Porta et al.
DOI - [10.1177/0042098011422570](https://doi.org/10.1177%2F0042098011422570)	
- Optimal Assignments of Numbers to Vertices, an article from Journal of the Society for Industrial and Applied Mathematics by L.H. Harper.
DOI - [10.1137/0112012](https://doi.org/10.1137/0112012)	
- A space-efficient parallel algorithm for computing betweenness centrality in distributed memory, an IEEE article by Nick Edmonds, Torsten Hoefler and Andrew Lumsdaine.
DOI - [10.1109/HIPC.2010.5713180](https://doi.org/10.1109/HIPC.2010.5713180)			
- Boost Graph Library Documentation:
[Bandwidth](https://www.boost.org/doc/libs/1_78_0/libs/graph/doc/bandwidth.html#sec:bandwidth)
[ith-Bandwidth](https://www.boost.org/doc/libs/1_78_0/libs/graph/doc/bandwidth.html#sec:ith-bandwidth)
[Brandes Betweenness Centrality](https://www.boost.org/doc/libs/1_78_0/libs/graph/doc/betweenness_centrality.html)
[Betweenness Centrality Clustering](https://www.boost.org/doc/libs/1_78_0/libs/graph/doc/bc_clustering.html)	
- Parallel Boost Graph Library Documentation:
[Betweenness Centrality](https://www.boost.org/doc/libs/1_61_0/libs/graph_parallel/doc/html/betweenness_centrality.html)
[Non-Distributed Betweenness Centrality](https://www.boost.org/doc/libs/1_61_0/libs/graph_parallel/doc/html/non_distributed_betweenness_centrality.html)	
- NetworkX Reference:
[Betweenness Centrality](https://networkx.org/documentation/stable/reference/algorithms/generated/networkx.algorithms.centrality.betweenness_centrality.html#networkx.algorithms.centrality.betweenness_centrality)
[Edge Betweenness Centrality](https://networkx.org/documentation/stable/reference/algorithms/generated/networkx.algorithms.centrality.edge_betweenness_centrality.html#networkx.algorithms.centrality.edge_betweenness_centrality)
- Brokerage Qualification in Ringing Operations, a Wiley article by Carlo Morselli and Julie Roy.
DOI - [10.1111/j.1745-9125.2008.00103.x](https://doi.org/10.1111/j.1745-9125.2008.00103.x)
- Robustness of the European power grid under intentional attack, a Physical Review E article by Ricard V. Solé, Martí Rosas-Casals, Bernat Corominas-Murtra and Sergi Valverde.
DOI - [10.1103/PhysRevE.77.026102](https://doi.org/10.1103/PhysRevE.77.026102)
- Making recommendations in a microblog to improve the impact of focal user by Shanchan Wu, Leanna Gong, William Rand and Louiqa Raschid, published in RecSys ‘12: Proceedings of the sixth ACM conference on Recommender systems.
DOI - [10.1145/2365952.2366010](https://doi.org/10.1145/2365952.2366010)	
- Scaling laws in the spatial structure of urban road networks, an Elsevier article by Stefan Lämmer, Björn Gehlsen and Dirk Helbing.
DOI - [10.1016/j.physa.2006.01.051](https://doi.org/10.1016/j.physa.2006.01.051)