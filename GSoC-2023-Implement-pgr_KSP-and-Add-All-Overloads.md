# Table of Contents
- [Proposal](#Proposal)
  - [Brief Description](#Brief-Description)
  - [State of the Project Before GSoC](#State-of-the-Project-Before-GSoC)
  - [Benefits to the Community](#Benefits-to-the-Community)
  - [Deliverables](#Deliverables)
  - [Detailed Proposal](#Detailed-Proposal)
- [Participants](#Participants)
- [Weekly Report and Plan](#Weekly-Report-and-Plan)
  - [Pre-bonding period](#Pre-bonding-period)
  - [Community Bonding Period (May 4 - May 28)](#Community-Bonding-Period-May-4---May-28)
  - [First Coding Period (May 29 - July 10)](#First-Coding-Period-May-29---July-10)
    - [Week 1 (May 29 - Jun 4)](#Week-1-May-29---Jun-4)
    - [Week 2 (Jun 5 - Jun 11)](#Week-2-Jun-5---Jun-11)
    - [Week 3 (Jun 12 - Jun 18)](#Week-3-Jun-12---Jun-18)
    - [Week 4 (Jun 19 - Jun 25)](#Week-4-Jun-19---Jun-25)
    - [Week 5 (Jun 26 - Jul 2)](#Week-5-Jun-26---Jul-2)
    - [Week 6 (Jul 3 - Jul 9)](#Week-6-Jul-3---Jul-9)
  - [First Evaluation Period(July 10 - July 14)](#First-Evaluation-PeriodJuly-10---July-14)
  - [Second Coding Period(July 14 - Aug 27)](#Second-Coding-PeriodJuly-14---Aug-21)
    - [Week 7 (Jul 14 - Jul 22)](#Week-7-Jul-14---Jul-22)
    - [Week 8 (Jul 23 - Jul 30)](#Week-8-Jul-23---Jul-30)
    - [Week 9 (Jul 31 - Aug 6)](#Week-9-Jul-31---Aug-6)
    - [Week 10 (Jul 7 - Aug 13)](#Week-10-Jul-7---Aug-13)
    - [Week 11 (Aug 14 - Aug 20)](#Week-11-Aug-14---Aug-20)
    - [Week 12 (Aug 21 - Aug 27)](#Week-12-Aug-21---Aug-27)
  - [Final Evaluation Period(Aug 28 - Sep 4)](#Final-Evaluation-PeriodAug-28---Sep-4)
- [Log of Pull Requests](#Log-of-Pull-Requests)
- [Final Report](#Final-Report)
- [References](#References)

# proposal
## Brief Description
The implementation of a pgr_yen() function that can calculate K shortest paths for various scenarios is essential for many applications. This project aims to implement a pgr_yen function that can handle five different scenarios that are one-to-one, one-to-many, many-to-one, many-to-many, and combinations of (source, target). By implementing such a function, we can efficiently and accurately find multiple 
shortest paths for different scenarios and improve the performance of various applications that rely on this functionality. 
This also includes the deprecation of pgr_ksp by making migration documentation of this new function.


## State of the Project Before GSoC
Signature of current pgr_KSP function:
```
pgr_KSP(Edges SQL, start vid, end vid, K, [options])
options: [directed, heap_paths]
RETURNS SET OF (seq, path_id, path_seq, node, edge, cost, agg_cost)
OR EMPTY SET
```
As of now, the pgr_ksp function is already there in pgRouting but it doesn’t have the mentioned overloads.
There are more functions based on pgr_ksp, so pgr_ksp acts as a base function for them. That’s why we need the implementation of pgr_yen with all the overloads: One-to-one, one-to-many, many-to-one, many-to-many, and combinations. Also, pgr_ksp is based on Yen’s algorithm and Postgres does not allow two functions with the same set of input parameters but with different output columns. So, it is more logical to rename it as pgr_yen.

## Benefits to the Community
Adding the pgr_yen function to pgRouting will be useful for various scenarios. A few are: 
- It can calculate at most k shortest paths between two nodes.
- It will work in the single source and single target scenario.
- It will work in the single source and multiple targets scenario.
- It will work in multiple sources and single target scenarios.
- It will work in multiple sources and multiple target scenarios.
- It will work for combinations of sources and targets as well. 
- These overloads will make the algorithm ready for more practical routing in real-world usage.
- Adding this algorithm to pgRouting will result in more functionalities in pgRouting which will help the current and future users and developers to use and integrate it with other algorithms. 

## Deliverables
The deliverables at the end of the GSoC period are:- 
- Implementation of pgr_yen( ) function with all overloads. 
- Code with detailed comments. 
- User’s documentation. 
- Return columns on all the overloads will be 
   seq,  path_id,  path_seq,  start_vid,  end_vid,  node,  edge,  cost,  agg_cost
- Documentation on how to migrate from pgr_ksp to pgr_yen.
- A wiki page for each week’s progress and product created. 
- Basic pgTap tests for the mentioned function equivalence with pgr_dijkstra when            
   k=1. 


## Detailed Proposal
[Detailed Proposal in PDF format](https://drive.google.com/file/d/1X10FRAg1xHCMR66LLDIGsD_at6Wi-oUR/view?usp=share_link)

## Participants
|Title|GitHub Handle|Name|
|----|----|----|
|1st Mentor|[@krashish8](https://github.com/krashish8)|Ashish Kumar|
|2nd Mentor|[@shobhit162](https://github.com/shobhit162)|Shobhit Chaurasia|
|Student Software Developer|[@Aniket-debug](https://github.com/Aniket-debug)|Aniket Agarwal|

# Weekly Report And Plan
## Pre-bonding-period
- [Task 1: Intent of application](https://github.com/pgRouting/GSoC-pgRouting/issues/269)
- [Task 2: Experience with GitHub & Git](https://github.com/Aniket-debug/GSoC-pgRouting/issues/1)
  - [Link for the PR](https://github.com/pgRouting/GSoC-pgRouting/pull/281)
- [Task 3: Build locally pgRouting](https://github.com/Aniket-debug/GSoC-pgRouting/issues/2)
- [Task 4: Get familiar with C++](https://github.com/Aniket-debug/GSoC-pgRouting/issues/4)
- [Task 5: Get familiar with pgRouting](https://github.com/Aniket-debug/GSoC-pgRouting/issues/5)

## Community Bonding Period (May 4 - May 28)
- Introduce myself to the community, interact with mentors,  and actively get involved in the discussion.
- Setting up the Development Environment
- Develop a better understanding of PostgreSQL, PostGIS and how they interact with pgRouting.
- Set up the wiki page to keep track of weekly progress.

## First Coding Period (May 29 - July 10)

### Week 1 (May 29 - Jun 4)
- Create the new one-to-one renamed function
- Reuse code of pgr_ksp wherever possible
- Deeply study pgr_ksp code and all files

### Week 1 Report
   - **Report Mail** - [SoC](https://lists.osgeo.org/pipermail/soc/2023-June/005027.html), [pgRouting-dev](https://lists.osgeo.org/pipermail/pgrouting-dev/2023-June/002441.html)
   - **The work I did in this week:**
       * Created the base branch Aniket-2023
       * Understand the working of the function and its calls
       * Added some comments in the main pgr_ksp.hpp file where the yen algorithm works
       * Study the video: [Link](https://video.osgeo.org/w/qC7HNRU783f6aqpysigF87)
       * With PR: [Link](https://github.com/pgRouting/pgrouting/pull/2521)
   - **My Plans for next week:**
      * Discuss the Doubts with meteors.
      * Understand the significance of Heap_Paths.
      * Will do Some changes in the Code to create a structure for one-to-many if time allows.

### Week 2 (Jun 5 - Jun 11)
- Create a basic skeleton for C, C++, SQL, and pgTap tests. 
- Go through Dijkstra-related work implemented with overloads on pgRouting.
- Start creating the pgr_yen() function.

### Week 2 Report
   - **Report Mail** - [SoC](https://lists.osgeo.org/pipermail/soc/2023-June/005035.html), [pgRouting-dev](https://lists.osgeo.org/pipermail/pgrouting-dev/2023-June/002446.html)
   - **The work I did in this week:**
       * Watch Twitch about the simplification of bdAstar
       * Added all the overloads in pgr_ksp and passed doc-queries
       * PR Link: [Link](https://github.com/pgRouting/GSoC-pgRouting/pull/295)
   - **My Plans for next week:**
      * Catch up on my week 2 work.
      * fix pgtap cases.

### Week 3 (Jun 12 - Jun 18)
- Read data from PostgreSQL. 
- Create C++ containers for passing SQL data to C++ containers for data processing. 
- Transfer data to C++ containers suitably for use with Yen.

### Week 3 Report
   - **Report Mail** - [SoC](https://lists.osgeo.org/pipermail/soc/2023-June/005043.html), [pgRouting-dev](https://lists.osgeo.org/pipermail/pgrouting-dev/2023-June/002451.html)
   - **The work I did in this week:**
       * Created new files: v6ksp.c, v6ksp_driver.cpp, and v6ksp_driver.h.
       * Removed all the changes made last week from ksp.c, ksp_driver.cpp, and ksp_driver.h.
       * Added docqueries for one-to-many, many-to-one, many-to-many, and combinations.
       * Made additional changes in several files to support the functionality of the newly added files.
       * PR Link: [Link](https://github.com/pgRouting/GSoC-pgRouting/pull/302)
   - **My Plans for next week:**
      * Catch up on my week 3 work.
      * Fix pgtap cases and some checks (the failing ones).

### Week 4 (Jun 19 - Jun 25)
- Creation of helper class, wrappers. 
- Implementing one-to-many, many-to-one, many-to-many and combinations code. 
- Transform result to C container for executing SQL queries. 

### Week 4 Report
   - **Report Mail** - [SoC](https://lists.osgeo.org/pipermail/soc/2023-June/005052.html), [pgRouting-dev](https://lists.osgeo.org/pipermail/pgrouting-dev/2023-June/002456.html)
   - **The work I did in this week:**
       * Did changes suggested by @krashish8 in the previous pull request [Link](https://github.com/pgRouting/GSoC-pgRouting/pull/302)
       * Study migration guide [Link]( https://docs.pgrouting.org/latest/en/migration.html)
       * PR Link: [Link](https://github.com/pgRouting/GSoC-pgRouting/pull/307)
   - **My Plans for next week:**
      * Catch up on my week 4 work.
      * Fix pgtap cases.

### Week 5 (Jun 26 - Jul 2)
- Creation of example queries using prRouting sample data.
- Work on the submissions required as a part of the first evaluation.

### Week 5 Report
   - **Report Mail** - [SoC](https://lists.osgeo.org/pipermail/soc/2023-July/005063.html), [pgRouting-dev](https://lists.osgeo.org/pipermail/pgrouting-dev/2023-July/002462.html)
   - **The work I did in this week:**
       * added start_vid and end_vid to the one-to-one overload
       * fixed pgtap tests (type_checks.pg)
       * PR Link: [Link](https://github.com/pgRouting/GSoC-pgRouting/pull/312)
   - **My Plans for next week:**
      * Catch up on my week 5 work.
      * Will start working on documentation.

### Week 6 (Jul 3 - Jul 9)
- Prepare user documentation. 
- Prepare a report for the first evaluation.

### Week 6 Report
   - **Report Mail** - [SoC](https://lists.osgeo.org/pipermail/soc/2023-July/005069.html), [pgRouting-dev](https://lists.osgeo.org/pipermail/pgrouting-dev/2023-July/002465.html)
   - **The work I did in this week:**
       * updated ksp doc
       * Added more docqueries
       * PR Link: [Link](https://github.com/pgRouting/GSoC-pgRouting/pull/316)
   - **My Plans for next week:**
      * Catch up on my week 6 work.
      * Will review my work with mentors and do the work accordingly.

## First Evaluation Period(July 10 - July 14)
-  Submit a working pgr_yen( ) function with its documentation (without pgTap tests).

## Second Coding Period(July 14 - Aug 27)
### Week 7 (Jul 14 - Jul 22)
- Work on the feedback provided from the first evaluation. 
- Learn to create pgTap tests. 

### Week 7 Report
   - **Report Mail** - [SoC](https://lists.osgeo.org/pipermail/soc/2023-July/005081.html), [pgRouting-dev](https://lists.osgeo.org/pipermail/pgrouting-dev/2023-July/002474.html)
   - **The work I did in this week:**
       * Fixed the pgtap test cases.
       * Fixed the documentation.
       * Removed the extraneous v4 files and combined them with the old files.
       * PR Link: [Link](https://github.com/pgRouting/GSoC-pgRouting/pull/322)
   - **My Plans for next week:**
      * Catch up on my week 7 work.

### Week 8 (Jul 23 - Jul 30)
- Fix all the bugs/problems and documentation details.

### Week 9 (Jul 31 - Aug 6)
- Write meaningful pgTap tests for the function, equivalence with Dijkstra when k=1 and for all the edge cases and functionalities.

### Week 10 (Aug 7 - Aug 13)
- Fix bugs in the unit test. 
- Create queries for documentation using the pgRouting sample data.

### Week 11 (Aug 14 - Aug 20)
- Review, Verify documentation 
- Migration documentation work.

### Week 12 (Aug 21 - Aug 27)
- Prepare PR to the main repository.
- Prepare the final report.
- Submit the complete project with all the required files and final report.
- Submit the mentor evaluation.

## Final Evaluation Period(Aug 28 - Sep 4)
-  Mentors will evaluate my work.
-  Mentors will submit my final evaluations.

# Log of Pull Requests

| Pull Request | Description | Date | Status |
| ------------ | ----------- | ---- | ------ |
| [#322](https://github.com/pgRouting/GSoC-pgRouting/pull/322) |  GSoC-2023: Aniket Agarwal Week 7 | July 16th, 2023 | merged |
| [#316](https://github.com/pgRouting/GSoC-pgRouting/pull/316) |  GSoC-2023: Aniket Agarwal Week 6 | July 9th, 2023 | merged |
| [#312](https://github.com/pgRouting/GSoC-pgRouting/pull/312) |  GSoC-2023: Aniket Agarwal Week 5 | July 2nd, 2023 | merged |
| [#307](https://github.com/pgRouting/GSoC-pgRouting/pull/307) |  GSoC-2023: Aniket Agarwal Week 4 | June 25th, 2023 | merged |
| [#302](https://github.com/pgRouting/GSoC-pgRouting/pull/302) |  GSoC-2023: Aniket Agarwal Week 3 | June 18th, 2023 | merged |
| [#295](https://github.com/pgRouting/GSoC-pgRouting/pull/295) |  GSoC-2023: Aniket Agarwal Week 2 | June 10th, 2023 | merged |
| [#290](https://github.com/pgRouting/GSoC-pgRouting/pull/290) |  GSoC-2023: Aniket Agarwal Week 1 | June 6th, 2023 | merged |

# Final Report

# References
- [pgRouting GSoC Ideas](https://github.com/pgRouting/pgrouting/wiki/GSoC-Ideas%3A-2023)
- [pgRouting Documentation](https://docs.pgrouting.org/latest/en/index.html)
- [Algorithms Index for pgRouting](https://docs.pgrouting.org/dev/en/genindex.html)
- [pgRouting Sample Graph Data for pgTap testing](https://docs.pgrouting.org/latest/en/sampledata.html)
- [[pgr_ksp() Documentation](https://docs.pgrouting.org/latest/en/pgr_KSP.html)
- [Wikipedia](https://en.wikipedia.org/wiki/Yen%27s_algorithm) Yen’s Algorithm
- [Boost](https://www.boost.org/doc/libs/1_78_0/libs/graph/doc/table_of_contents.html)  Library
- [pgr_dijkstra()](https://docs.pgrouting.org/latest/en/pgr_dijkstra.html#pgr-dijkstra) Documentation
- [OSGeo GSoC](https://wiki.osgeo.org/wiki/Google_Summer_of_Code_Recommendations_for_Students) recommendation
- [GSoC](https://summerofcode.withgoogle.com/rules) Program rules



