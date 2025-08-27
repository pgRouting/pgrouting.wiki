# Table of Contents 
* [Proposal](https://github.com/pgRouting/pgrouting/wiki/GSoC-2025-Bandwidth-Algorithm#proposal)
  * [Brief Description](https://github.com/pgRouting/pgrouting/wiki/GSoC-2025-Bandwidth-Algorithm#brief-description)
  * [State of the Project Before GSoC](https://github.com/pgRouting/pgrouting/wiki/GSoC-2025-Bandwidth-Algorithm#state-of-the-project-before-gsoc)
  * [Deliverables](https://github.com/pgRouting/pgrouting/wiki/GSoC-2025-Bandwidth-Algorithm#deliverables)
  * [Detailed Proposal](https://github.com/pgRouting/pgrouting/wiki/GSoC-2025-Bandwidth-Algorithm#detailed-proposal)
* [Participants](https://github.com/pgRouting/pgrouting/wiki/GSoC-2025-Bandwidth-Algorithm#participants)
* [Timeline](https://github.com/pgRouting/pgrouting/wiki/GSoC-2025-Bandwidth-Algorithm#timeline)
  * [Community Bonding Period (May 8 - June 1)](https://github.com/pgRouting/pgrouting/wiki/GSoC-2025-Bandwidth-Algorithm#community-bonding-period) 
  * [First Coding Period](https://github.com/pgRouting/pgrouting/wiki/GSoC-2025-Bandwidth-Algorithm#first-coding-period)
    * [Week 1 (June 2 - June 8)](https://github.com/pgRouting/pgrouting/wiki/GSoC-2025-Bandwidth-Algorithm#week-1)
    * [Week 2 (June 9 - June 15)](https://github.com/pgRouting/pgrouting/wiki/GSoC-2025-Bandwidth-Algorithm#week-2)
    * [Week 3 (June 16 - June 22)](https://github.com/pgRouting/pgrouting/wiki/GSoC-2025-Bandwidth-Algorithm#week-3)
    * [Week 4 (June 23 - June 29)](https://github.com/pgRouting/pgrouting/wiki/GSoC-2025-Bandwidth-Algorithm#week-4)
    * [Week 5 (June 30 - July 6)](https://github.com/pgRouting/pgrouting/wiki/GSoC-2025-Bandwidth-Algorithm#week-5)
    * [Week 6 (July 7 - July 13)](https://github.com/pgRouting/pgrouting/wiki/GSoC-2025-Bandwidth-Algorithm#week-6)
  * [Second Coding Period](https://github.com/pgRouting/pgrouting/wiki/GSoC-2025-Bandwidth-Algorithm#second-coding-period)
    * [Week 7 (July 15 - July 20)](https://github.com/pgRouting/pgrouting/wiki/GSoC-2025-Bandwidth-Algorithm#week-7)
    * [Week 8 (July 21 - July 27)](https://github.com/pgRouting/pgrouting/wiki/GSoC-2025-Bandwidth-Algorithm#week-8)
    * [Week 9 (July 28 - August 3)](https://github.com/pgRouting/pgrouting/wiki/GSoC-2025-Bandwidth-Algorithm#week-9)
    * [Week 10 (August 4 - August 10)](https://github.com/pgRouting/pgrouting/wiki/GSoC-2025-Bandwidth-Algorithm#week-10)
    * [Week 11 (August 11 - August 17)](https://github.com/pgRouting/pgrouting/wiki/GSoC-2025-Bandwidth-Algorithm#week-11)
    * [Week 12 (August 18 - August 24)](https://github.com/pgRouting/pgrouting/wiki/GSoC-2025-Bandwidth-Algorithm#week-12)
* [Log of Pull Requests](https://github.com/pgRouting/pgrouting/wiki/GSoC-2025-Bandwidth-Algorithm#log-of-pull-requests)
* [Final Report](https://github.com/pgRouting/pgrouting/wiki/GSoC-2025-Bandwidth-Algorithm#final-report)
* [References](https://github.com/pgRouting/pgrouting/wiki/GSoC-2025-Bandwidth-Algorithm#references)

# Proposal
## Brief Description
This project aims to add Bandwidth Boost Graph Library Algorithm for pgRouting.
## State of the Project Before GSoC
Bandwidth algorithm has not been implemented in pgRouting. However, from the graph metrics of the Boost Graph Library, only [brandes_betweenness_centrality](https://www.boost.org/doc/libs/1_87_0/libs/graph/doc/betweenness_centrality.html) has been implemented in pgRouting so far.
## Deliverables
*  Implementation of pgr_bandwidth() function.
*  Code with detailed comments.
*  User's documentation.
*  A wiki page for each week's progress and product created.
*  Basic pgTap tests for the mentioned functions.
*  Integration examples with existing pgRouting algorithms.
## Detailed Proposal
[Detailed Proposal link](https://docs.google.com/document/d/1edcE86PJLIpyETHHRDnmGc62hQ-bvu2CQrVtVfbmDpc/edit?usp=sharing)
## Participants

Title | GitHub Handle | Name
--- | --- | ---
1st Mentor | [@robe2](https://github.com/robe2) | Regina Obe
2nd Mentor | [@cvvergara](https://github.com/cvvergara) | Vicky Vergara
3rd Mentor | [@sanak](https://github.com/sanak) | Ko Nagase
4th Mentor | [@iosefa](https://github.com/iosefa) | Iosefa Percival
Student Developer | [@Saloni-2005](https://github.com/Saloni-2005) | Saloni Kumari

## Timeline
### Community Bonding Period (May 8 - June 1)
* Introduce myself to the community, interact with my mentors, and learn more about pgRouting. 
* Understand the coding style, generating documentation, and the interaction of pgRouting with other applications. 
* Set up a wiki page to keep track of my progress. 
* Make a branch in the GSoC_pgRouting repository where I will push my weekly code. 
* Review pgRouting C++ coding style from Google C++ coding style guide. 
* Participate in community discussions, meetings, or forums to engage with the project
  ### Community Bonding Period Report 
  * Created [OSGeo profile](https://wiki.osgeo.org/wiki/User_talk:Saloni2005) and linked it to the GSoC 2025 [Accepted Students wiki page](https://wiki.osgeo.org/wiki/Google_Summer_of_Code_2025_Accepted#Accepted_Proposals).
  * Set up [project wiki page](https://github.com/pgRouting/pgrouting/wiki/GSoC-2025-Bandwidth-Algorithm) with project summary, and placeholders for weekly reports and deliverables.
  * Initialized basic folder structure for the Bandwidth algorithm implementation in pgRouting.
  * Explored pgRouting and Boost Graph Library to understand integration and function design.
  * Interacted with mentors and participated in community discussions for onboarding and project clarity.
  * Ready for coding phase with a clear understanding of next steps: C++ implementation, SQL wrapping, and testing setup.


## First Coding Period

### Week 1

* Original Plan 

  * Review BGL’s Bandwidth algorithm.

  * Design data structures for pgr_bandwidth().

* Revised Plan:
  * Focused on setting up file structure to support later development.

* Work Done:

  * Created foundational files for pgr_bandwidth() implementation:

    * SQL: bandwidth.sql, _bandwidth.sql

    * Include: bandwidth_driver.h, bandwidth.hpp, bandwidth_process.h

    * Src: bandwidth_driver.cpp, bandwidth_process.cpp, bandwidth.c

* Plan for Next Week:
  * No major progress expected due to final exams (June 9–15).

  * Will resume implementation and testing in Week 3.

* Blockers:
  * Final exams during Week 2 (non-technical).

* PR links : [#441 ](https://github.com/pgRouting/GSoC-pgRouting/pull/441)  ,  [#443](https://github.com/pgRouting/GSoC-pgRouting/pull/443)

### Week 2

* Original Plan:

  * Create initial SQL function interface

  * Develop C++ bandwidth calculation algorithm

* Revised Plan:
  * Focus shifted to resolving structural and naming issues across files

  * Postpone logic implementation until after final exams

  * Prioritize clean, consistent codebase setup for upcoming development

* Work Done:
  * Fixed naming issues and removed duplicate/unnecessary files

  * Renamed files for consistency and clarity

  * Updated license headers across all implementation files

  * Modified CMakeLists.txt accordingly

  * Attended project meetings (June 8 & 9)

  * Implemented mentor feedback

  * Updated wiki documentation

* PR link : [#445](https://github.com/pgRouting/GSoC-pgRouting/pull/445)

* Plan for Week 3:

  * Resolve compilation errors

  * Resume full development

  * Catch up on pending work

* Blockers:

  * None

### Week 3

* Original Plan:

  * Implement basic driver to connect SQL and C++

  * Create data pipeline from SQL input to graph representation

* Revised Plan:

  * Focus shifted to resolving compilation errors.

  * Focused on resolving conflicts.

* Work Done:
  * Fixed parameters and data types based on my algorithm

  * Resolved the merge conflicts

  * Resolved compilation errors to reach a stable compilation point

  * Attended project meetings (June 16 & 20)

  * Implemented mentor feedback

  * Updated wiki documentation

* PR link : [#454](https://github.com/pgRouting/GSoC-pgRouting/pull/454) , [#453](https://github.com/pgRouting/GSoC-pgRouting/pull/453) , [#450](https://github.com/pgRouting/GSoC-pgRouting/pull/450)

* Plan for Week 4:

  * Start testing processes.

  * Develop PostgreSQL integration methods

* Blockers:

  * None

### Week 4

* Original Plan:

  * Incorporate core bandwidth calculation logic

  * Develop error handling and edge cases

* Revised Plan:

  * Focus shifted to resolving compilation errors

  * Focused on resolving parameter mismatches and type issues in C++ binding

* Work Done:

  * Fixed parameters and data types based on Boost algorithm implementation

  * Resolved all compilation errors to achieve a stable build

  * Resolved previous merge conflicts

  * Added types_check.pg test file to begin testing the input types

  * Attended project meetings (June 23)

  * Collaborated with mentors for review and feedback

  * Updated the wiki documentation

* PR link: [#456](https://github.com/pgRouting/GSoC-pgRouting/pull/456)

* Plan for Week 5 (June 30 – July 6):

  * Start the doc-queries testing process

  * Begin work on PostgreSQL integration methods for testing

* Blockers:

  * None

### Week 5

* Original plan

  * Write comprehensive documentation
  * Add performance optimizations
  * Prepare for midterm evaluation

* Revised plan 

  * Focus shifted to resolving compilation errors
  * Started testing process

* Work done

  * Fixed parameters and data types based on my algorithm
  * Resolved the merge conflicts
  * Resolved compilation errors to reach a stable compilation point
  * Implemented mentor feedback
  * Updated wiki documentation

* PR link: [#463](https://github.com/pgRouting/GSoC-pgRouting/pull/463)

* Plan for Week 6 (July 7 – July 14)

  * Develop PostgreSQL integration methods

* Blockers:
  * None

### Week 6

* Original Plan:

  * Write comprehensive documentation

  * Add performance optimizations

* Revised Plan:

  * Focus shifted to resolving compilation errors

  * Started testing process

* Work Done:

  * Fixed parameters and data types based on my algorithm
  * Passed the `style_check` and `check_query` test
  * Added initial `docqueries/metrics/bandwidth.result` file for test comparisons
  * Removed trailing whitespaces and cleaned up `metrics_process.cpp` and `bandwidth.c`
  * Commented out unnecessary code in `metrics_driver.c` to focus on current scope
  * Updated result files to reflect latest changes

  * Implemented mentor feedback
  * Attended project meetings (July 7)
  * Collaborated with mentors for review and feedback
  * Updated wiki documentation

* PR Link: [#465](https://github.com/pgRouting/GSoC-pgRouting/pull/465)

* Plan for Week 7:

  * Develop PostgreSQL integration methods

* Blockers:

  * None

## Second Coding Period
### Week 7

* Original Plan:

  * Address feedback from midterm evaluation

  * Review pgTap test framework details

  * Begin writing unit tests for pgr_bandwidth()

  * Test with various input formats

* Revised Plan:

  * Submitted the midterm evaluation

  * Began fixing code issues causing test failures

  * Postponed new test writing until stable build is achieved

* Work Done:

  * Updated test.conf with relevant PostgreSQL entries

  * Cleaned up result output to match expected formatting

  * Validated output against expected results

  * Resolved all Ctrl+M line ending issues

  * Re-ran check_query and style_check; initially passed but later failed due to further code issues

  * Coordinated with mentors for final review and midterm readiness
  * Attended project meetings (July 14)

  * Wiki documentation updated

* PR Link: [#470](https://github.com/pgRouting/GSoC-pgRouting/pull/470)

* Plan for Week 8:

  * Review feedback and plan for second coding phase

  * Fix the Bandwidth algorithm logic

  * Start performance benchmarking and edge-case handling

* Blockers:

  * None

### Week 8

* Original Plan:

  * Create comprehensive pgTap tests

  * Write tests for edge cases and error handling

  * Set up test queries with sample data

* Revised Plan:

  * Created pgtap test files

* Work Done:

  * Updated `no_crash_test.sql` to add pgr_bandwidth
  * Added `pgtap/metrics/bandwidth/no_crash_test.pg` 
  * Added `pgtap/metrics/bandwidth/inner_query.pg` 
  * Added `pgtap/metrics/bandwidth/edge_cases.pg` 
  * Updated the code as the mentors reviewed.
  * Coordinated with mentors for reviews.
  * Removed unnecessary edge cases. 

* PR Link: [#473](https://github.com/pgRouting/GSoC-pgRouting/pull/473)

* Plan for Week 9:

  * Review feedback 

  * Check why check_query is failing and then fix it.

* Blockers:

  * None

### Week 9

* Original Plan:

  * Create advanced usage examples
  * Test with real-world road network data
  * Add performance benchmarks
  * Update documentation with performance notes

* Revised Plan:

  * Started the documentation of the algorithm

* Work Done:

  * Updated `bandwidth.pg` & `bandwidth.result` to pass the check queries.
  * Added `doc/metrics/pgr_bandwidth.rst`
  * Updated `doc/metrics/CMakeLists.txt` to add pgr_bandwidth
  * Updated `doc/_static/page_history.js` to include the new page with history for bandwidth
  * Updated the code as the mentors reviewed.
  * Coordinated with mentors for reviews.
  * Attended weekly meet which was held on 28th of July 2025

* PR Link: [#474](https://github.com/pgRouting/GSoC-pgRouting/pull/474)

* Plan for Week 10:

  * Review feedback 

  * Continue with documentation

* Blockers:

  * None

### Week 10

* Original Plan:

  * Fix bugs identified in testing
  * Optimize performance for large graphs
  * Implement any additional features requested
  * Refine documentation based on feedback

* Revised Plan:

  * Updated the documentation
  * Added some queries

* Work Done:

  * Updated `doc/metrics/pgr_bandwidth.rst` to add graphs and additional examples
  * Added more queries in `bandwidth.pg`
  * Updated `bandwidth.result` as per queries
  * Updated the code as the mentors reviewed.
  * Coordinated with mentors for reviews.
  * Attended weekly meet which was held on 4th of August 2025

* PR Link: [#478](https://github.com/pgRouting/GSoC-pgRouting/pull/478)

* Plan for Week 11:

  * Review feedback 
  * Complete with documentation

* Blockers:

  * None

### Week 11

* Original Plan:

  * Final code review and cleanup
  * Ensure all tests pass across environments
  * Complete project documentation
  * Prepare and submit final evaluation report

* Revised Plan:

  * Complete the documentation
  * Inserted the vertices in order of their id
  * To pass all the checks

* Work Done:

  * Updated `src/metrics/metrics_driver.cpp` to insert vertices in order of id
  * Updated `bandwidth.result` as per new order of id
  * Updated the code as the mentors reviewed.
  * Coordinated with mentors for reviews.

* PR Link: [#481](https://github.com/pgRouting/GSoC-pgRouting/pull/481)

* Plan for Week 12:

  * Review feedback 
  * Make the final report

* Blockers:

  * None

### Week 12

* Original Plan:

  * Final code review and cleanup
  * Ensure all tests pass across environments
  * Complete project documentation
  * Prepare and submit final evaluation report

* Revised Plan:

  * Raise the final PR
  * Make sure all the checks are paasing
  * Review feedback

* Work Done:

  * Raised the issue in pgRouting/pgrouting repo
  * Raise the final PR in pgRouting/pgrouting repo in develop branch
  * Did some last moment sql changes
  * Added my name to introduction.rst
  * Attended meeting on August 20

* PR Link: [#2953](https://github.com/pgRouting/pgrouting/pull/2953)
* Issue Link :  [#2951](https://github.com/pgRouting/pgrouting/issues/2951)

## Log of Pull Requests
Link to pull requests made in GSoC-pgRouting repository

Pull Request | Description | Date | Status
--- | --- | --- | ---
[#441](https://github.com/pgRouting/GSoC-pgRouting/pull/441) |Week 1|June 3|Closed
[#443](https://github.com/pgRouting/GSoC-pgRouting/pull/443) |Week 1|June 7|Merged
[#445](https://github.com/pgRouting/GSoC-pgRouting/pull/445) |Week 2|June 9|Merged
[#454](https://github.com/pgRouting/GSoC-pgRouting/pull/454) |Week 3|June 20|Merged
[#456](https://github.com/pgRouting/GSoC-pgRouting/pull/456) |Week 4|June 23|Merged
[#463](https://github.com/pgRouting/GSoC-pgRouting/pull/463) |Week 5|July 1|Merged
[#465](https://github.com/pgRouting/GSoC-pgRouting/pull/465) |Week 6|July 7|Merged
[#470](https://github.com/pgRouting/GSoC-pgRouting/pull/470) |Week 7|July 14|Merged
[#473](https://github.com/pgRouting/GSoC-pgRouting/pull/473) |Week 8|July 22|Merged
[#474](https://github.com/pgRouting/GSoC-pgRouting/pull/474) |Week 9|July 29|Merged
[#478](https://github.com/pgRouting/GSoC-pgRouting/pull/478) |Week 10|August 5|Merged
[#481](https://github.com/pgRouting/GSoC-pgRouting/pull/481) |Week 11|August 14|Merged
[#2953](https://github.com/pgRouting/pgrouting/pull/2953)    |Week 12|August 20|Merged

## Final Report
Report Mail : [OSGeo Discourse](https://discourse.osgeo.org/t/gsoc-2025-final-report-implementation-of-bandwidth-algorithm-to-pgrouting/149100)

Hello everyone,

With GSoC coming to an end, I hereby present my final report of the work I have done over the past three months. It has been an amazing experience and great learning, working with the pgRouting community and mentors. This report follows the guidelines set by [Google](https://developers.google.com/open-source/gsoc/help/work-product) 

### Title:

  * Implementation of Bandwidth Algorithm to pgRouting
### Organisation:

  * pgRouting under OSGeo
### Abstract:

  * This GSoC project deals with the implementation of the bandwidth algorithm in pgRouting.
  * `pgr_bandwidth()` : This function is used to Calculate the bandwidth of an undirected graph.


### The addition that my project brought to pgRouting: 
  * My project added the code, documentation (with the docqueries), and the pgTAP tests of `pgr_bandwidth`

### The State of the Project Before GSoC:

  * Until now, bandwidth has not been implemented in pgRouting. However, from the graph metrics of the Boost Graph Library, only [brandes_betweenness_centrality](https://www.boost.org/doc/libs/1_87_0/libs/graph/doc/betweenness_centrality.html) has been implemented in pgRouting so far.

### Potential Future Work : 

  * Improve the bandwidth calculation to work with more types of graphs
  * Find better ways to reduce graph bandwidth automatically
  * Create tools to help people understand how graph bandwidth works
  * Make the algorithm faster and more efficient for large networks
  * Add more ways to visualize and analyze graph structure

### Links:

* Pull Requests:
  * Final Pull Request: [#2953 : Final PR](https://github.com/pgRouting/pgrouting/pull/2953)
  * Intermediate pull requests: [Intermediate PRs](https://github.com/pgRouting/GSoC-pgRouting/pulls?q=is%3Apr+is%3Aclosed+author%3ASaloni-2005)

### Acknowledgments:

I am deeply grateful to the pgRouting and OSGeo community for being so welcoming and supportive throughout my GSoC journey. The encouragement, collaborative spirit, and openness to share knowledge created an environment where I could learn, contribute, and grow with confidence. The sense of belonging within the community made this experience truly enjoyable and inspiring.

## References
1. [Bandwidth - Boost Graph Library](https://www.boost.org/doc/libs/1_82_0/libs/graph/doc/bandwidth.html#sec:bandwidth)
2. [Graph Bandwidth : Wikipedia](https://en.wikipedia.org/wiki/Graph_bandwidth)
