Table of Contents
=================

   * [Proposal](#proposal)
      * [Brief Description](#brief-description)
      * [State of the Project Before GSoC](#state-of-the-project-before-gsoc)
      * [Deliverables](#deliverables)
      * [Detailed Proposal](#detailed-proposal)
   * [Participants](#participants)
   * [Timeline](#timeline)
      * [Community Bonding Period](#community-bonding-period)
         * [Week -1 & Week 0](#week--1--week-0)
      * [First Coding Period](#first-coding-period)
         * [Week 1](#week-1)
         * [Week 2](#week-2)
         * [Week 3](#week-3)
         * [Week 4](#week-4)
      * [Second Coding Period](#second-coding-period)
         * [Week 5](#week-5)
         * [Week 6](#week-6)
         * [Week 7](#week-7)
         * [Week 8](#week-8)
      * [Third Coding Period](#third-coding-period)
         * [Week 9](#week-9)
         * [Week 10](#week-10)
         * [Week 11](#week-11)
         * [Week 12](#week-12)
   * [Log of Pull Requests](#log-of-pull-requests)
   * [Slides](#slides)
   * [Final Report](#final-report)
   * [Weekly Reports](#weekly-reports)
      * [Third Evaluation Period](#third-evaluation-period)
         * [Week 12](#week-12)
         * [Week 11](#week-11)
         * [Week 10](#week-10)
         * [Week 9](#week-9)
      * [Second Evaluation Period](#second-evaluation-period)
         * [Week 8](#week-8)
         * [Week 7](#week-7)
         * [Week 6](#week-6)
         * [Week 5](#week-5)
      * [First Evaluation Period](#first-evaluation-period)
         * [Week 4](#week-4)
         * [Week 3](#week-3)
         * [Week 2](#week-2)
         * [Week 1](#week-1)
      * [Community Bonding Period](#community-bonding-period)
         * [Week -1 and Week 0](#week--1--week-0)
         * [Meeting Discussions](#meeting-discussions)
         * [Tasks](#tasks)
      * [Pre-Bonding Period](#pre-bonding-period)
   * [References](#references)

# Proposal

## Brief Description

This project aims to implement the King Ordering Algorithm and Minimum Degree Ordering Algorithm from the Boost Graph Library into pgRouting, expanding its graph reordering capabilities beyond the existing Cuthill-McKee ordering. These algorithms optimize graph structures for improved numerical solver performance in scientific computing and network analysis. The King Ordering Algorithm minimizes graph bandwidth by reordering vertex indices based on pseudo-degree, reducing adjacency gaps and enhancing sparse matrix computations. The Minimum Degree Ordering Algorithm reduces fill-in during Cholesky factorization by reordering matrix rows to minimize nonzero elements introduced during Gaussian elimination. By integrating these algorithms, pgRouting will offer more efficient preprocessing options, benefiting large-scale network analysis and pathfinding tasks. Deliverables include the implementation of pgr_kingOrdering() and pgr_minimumDegreeOrdering(), comprehensive documentation, test cases ensuring correctness, and regular progress updates.

## State of the Project Before GSoC

Before this project, pgRouting did not support the King Ordering or Minimum Degree Ordering
algorithms. The only implemented graph reordering algorithm available was the Cuthill-McKee
ordering. Adding these new algorithms will expand pgRouting's capabilities for graph
preprocessing and optimization.

## Deliverables

- Implementation of pgr_kingOrdering() and pgr_minimumDegreeOrdering()
functions.
- Code with detailed and essential comments following the style guide and best practices.
- User documentation for both functions.
- Basic pgTap test cases to ensure correctness and stability.
- A wiki page detailing weekly progress.
- Detailed reports for the first and final evaluations.
## Detailed Proposal 

[Detailed Proposal Link (Google Doc)](https://docs.google.com/document/d/1hyuFNc9Aw2JAcUMo-Ey4KMF1ZxHCHoUHTyHUrLQ17jU/edit?usp=sharing)


## Participants

| Title | GitHub Handle | Name |
| ----- | ------------- | ---- |
| 1st Mentor | [@cvvergara](https://github.com/cvvergara)| Vicky Vergara |
| 2nd Mentor | [@robe2](https://github.com/robe2) | Regina Obe |
| 3rd Mentor | [@iosefa](https://github.com/iosefa) | Iosefa Percival|
| 4th Mentor | [@sanak](https://github.com/sanak) | Ko Nagase |
| Student Developer | [@wifi](https://github.com/wifiBlack) | Fan Wu |

# Timeline

## Community Bonding Period
- Introduce myself to the pgRouting mentors and the broader community to begin building connections.
- Set up and configure the development environment required for contributing to pgRouting.
- Explore and understand the pgRouting codebase, development workflow, and best practices.
- Study pgTap and the Boost Graph Library to prepare for effective development and testing.
- Create and regularly update a personal wiki page to document weekly project progress.
- Actively participate in community meetings, discussions, and forums to stay engaged and informed.
- Deepen my understanding of PostgreSQL and PostGIS to support development and integration tasks.

### Week -1 & Week 0

- Reach out to pgRouting mentors and community members to introduce myself and begin building rapport.
- Install and configure all necessary tools to establish a functional development environment for pgRouting.
- Create a wiki page to document and track the weekly progress of my project.

## First Coding Period 

### Week 1 

TBD

### Week 2 
TBD

### Week 3 

TBD

### Week 4 
TBD

## Second Coding Period 

### Week 5 
TBD

### Week 6 

TBD

### Week 7 

TBD

### Week 8 

TBD

## Third Coding Period 

### Week 9 

TBD

### Week 10 

TBD

### Week 11  
TBD

### Week 12 

TBD

# Log of Pull Requests

[Link to all the Pull Requests made in GSoC-pgRouting repository](https://github.com/pgRouting/GSoC-pgRouting/pulls?q=is%3Apr+author%3Akrashish8)

| Pull Request | Description | Date | Status |
| ------------ | ----------- | ---- | ------ |
| [# 1604](https://github.com/pgRouting/pgrouting/pull/) | TBD |TBD| TBD |
# Slides

TBD

# Final Report

TBD

6. **Links**:

(i) **Code Documentation**:

TBD

(ii) **Tags**:

TBD

(iii) **Pull Requests**:

TBD

(iv) **Wiki Pages**:

TBD

7. **Images**:

TBD

8. **Media**:

TBD

# Weekly Reports

## Third Evaluation Period

### Week 12 

* **Report Mail** - TBD

* **What did I get done this week?**

TBD

* **What do I plan on doing next week?**
TBD

### Week 11 
TBD



### Week 10 



### Week 9 



### Week 8 



### Week 7 



### Week 6 



### Week 5 



## First Evaluation Period 

### Week 4 



### Week 3 



### Week 2 



### Week 1  

- What I got done this week?
 - [x] Completed tasks planned last week, including studying BGL and pgRouting documentation.
    
 - [x] Finalized the wiki and weekly report setup.
    
 - [x] Planned the initial implementation structure for pgr_kingOrdering() and pgr_minimumDegreeOrdering()
    
 - [x] Opened a pull request with the following contributions:
    - Added my name to doc/src/pgRouting-introduction.rst.
    - Built the basic structure for King Ordering and Minimum Degree Ordering algorithms:
        - include/drivers/ordering/kingOrdering_driver.h
        - include/drivers/ordering/minimumDegreeOrdering_driver.h
        - include/ordering/kingOrdering.hpp 
        - include/ordering/minimumDegreeOrdering.hpp
        - sql/ordering/_kingOrdering.sql
        - sql/ordering/_minimumDegreeOrdering.sql
        - sql/ordering/kingOrdering.sql
        - sql/ordering/minimumDegreeOrdering.sql
        - src/ordering/kingOrdering.c
        - src/ordering/minimumDegreeOrdering.c
        - src/ordering/ordering_driver.cpp
        - Updated corresponding CMakeLists.txt in sql/ordering/ and src/ordering/
            
- What I Plan on doing next week?
  - Set up a testing framework using pgTap for both algorithms.   
  - Document usage and examples.  
  - Continue refining the wiki and weekly planning.

- Am I Blocked on anything? 

  No


- Links

  - [Link to PR](https://github.com/pgRouting/GSoC-pgRouting/pull/444)
  - [Link to my wiki page](https://github.com/pgRouting/pgrouting/wiki/GSoC-2025-King-Ordering-Algorithm-and-Minimum-Degree-Ordering-Algorithm#week-1)
  - [Link to forked repository](https://github.com/wifiBlack/GSoC-pgRouting)

## Community Bonding Period 

### Week -1 & Week 0

- What I got done this week?
  - [x] Finished up cleaning up the Wiki template and started filling in the relevant fields.
  - [x] Finished filling up the OSGeos wiki for OSGeo-GSoC 2025.
  - [x] Attended introductory meeting on May 19.
  - [x] Set up local dev environment.

- What I Plan on doing next week?
  - Finish up and streamline the wiki and weekly reports.
  - Go through and study BGL documentation for king ordering algorithm and minimum degree ordering algorithm.
  - Go through pgRouting docs.
  - Start planning how to implement pgr_kingOrdering() & pgr_minimumDegreeOrdering and the work for the coding period starting from next week.
  - Create my own branch (from develop/upstream)
  - Plan out how to structure my weeks and daily routine to meet the Mid-Term Evaluation deliverables

- Am I Blocked on anything? 

  No


## Pre-Bonding Period (February 27 - April 8)

- [Task 1: Intent of application](https://github.com/pgRouting/GSoC-pgRouting/issues/400)
- [Task 2: Experience with GitHub & Git](https://github.com/wifiBlack/GSoC-pgRouting/issues/1)
- [Task 3: Build locally pgRouting](https://github.com/wifiBlack/GSoC-pgRouting/issues/2)
- [Task 4: Get familiar with C++](https://github.com/wifiBlack/GSoC-pgRouting/issues/4)
- [Task 5: Get familiar with pgRouting](https://github.com/wifiBlack/GSoC-pgRouting/issues/5)

# References

1. [Boost king_ordering](https://www.boost.org/doc/libs/1_56_0/libs/graph/doc/king_ordering.html)
2. [Boost minimum_degree_ordering](https://www.boost.org/doc/libs/1_56_0/libs/graph/doc/minimum_degree_ordering.html)
3. [Wikipedia: Minimum degree algorithm](https://en.wikipedia.org/wiki/Minimum_degree_algorithm)
4. [Sparse Matrix Reordering Algorithms for Cluster Identification](https://citeseerx.ist.psu.edu/document?repid=rep1&type=pdf&doi=e25d8e60bf43d622226c4dc891fb0c2e1a46cb24)
