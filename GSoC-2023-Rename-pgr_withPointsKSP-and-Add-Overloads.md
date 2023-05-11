# Table of Contents
- [Proposal](#Proposal)
  - [Brief Description](#Brief-Description)
  - [State of the Project Before GSoC](#State-of-the-Project-Before-GSoC)
  - [Benefits to the Community](#Benefits-to-the-Community)
  - [Deliverables](#Deliverables)
  - [Detailed Proposal](#Detailed-Proposal)
- [Participants](#Participants)
- [Weekly Report and Plan](#Weekly-Report-and-Plan)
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
    - [Week 10 (Jul 7 - Aug 13)](#Week-10-Aug-7---Aug-13)
    - [Week 11 (Aug 14 - Aug 20)](#Week-11-Aug-14---Aug-20)
    - [Week 12 (Aug 21 - Aug 27)](#Week-12-Aug-21---Aug-27)
  - [Final Evaluation Period(Aug 28 - Sep 4)](#Final-Evaluation-PeriodAug-28---Sep-4)
- [Log of Pull Requests](#Log-of-Pull-Requests)
- [Final Report](#Final-Report)
# Proposal
## Brief Description
The project aims to rename the pgr_withPointsKSP to pgr_yen_withPoints and implement all its overloads.<br>
Yen's algorithm computes single-source K-shortest loopless paths for a graph with non-negative edge cost. It employs any shortest path algorithm to find the best path, then proceeds to find K − 1 deviations of the best path.<br>
Sometimes the applications work “on the fly” starting from a location that is not a vertex in the graph. Those locations, in pgRouting, are called points of interest.So this function will modify the graph to include these points of interest and, using Yen’s Algorithm finds K shortest paths.


## State of the Project Before GSoC
Currently, the pgRouting repository implements the pgr_withPointsKSP function with only single signature (one to one).<br><br>
**Current Signature**

```
pgr_withPointsKSP(Edges SQL, Points SQL start vid, end vid, K, [options])
options: [directed, heap_paths, driving_side, details]
RETURNS SET OF (seq, path_id, path_seq, node, edge, cost, agg_cost)
OR EMPTY SET
```
However, it is not an official pgRouting function but its available for users. 


## Benefits to the Community

- Adding all overloads will refrain users from writing and executing multiple queries.
- Proposed Signatures :-
```
pgr_yen_withPoints(Edges SQL, Points SQL, start vid, end vid, K,[options])
pgr_yen_withPoints(Edges SQL, Points SQL, start vid, end vids, K,[options])
pgr_yen_withPoints(Edges SQL, Points SQL, start vids, end vid, K,[options])
pgr_yen_withPoints(Edges SQL, Points SQL, start vids, end vids,K,[options])
pgr_yen_withPoints(Edges SQL, Points SQL, Combinations SQL, K,[options])
options: [directed, heap_paths, driving_side, details])
RETURNS SET OF (seq, path_id, path_seq, start_vid, end_vid, node, edge, cost, agg_cost)
OR EMTPY SET
```
- The proposed function will return the same set of columns for all overloads, reducing users' and developers’ developing time.
- The function will help users to calculate the K Shortest Paths not only between two vertices but also between the points (such as restaurants, supermarkets, etc.) closer to the particular edge and combinations of two.
- Why the name is to be changed:
  - using the algorithm's author name, which will generalize better with the users and will help them to look up for the function in documentation easily.
  - Postgres does not allow two functions with the same set of input parameters but with different output columns
  - Adding these algorithms to pgRouting will result in more functionalities in pgRouting which will help the current and future users and developers to use and integrate with other algorithms.


## Deliverables
- pgr_withPointsKSP => pgr_yen_WithPoints
- Have pgr_yen_WithPoints with all overloads:
  - one to one
  - one to many
  - many to one
  - many to many
  - combinations
- driving_side CHAR: Value in [r,R,L,l] indicating if the driving side is:
  - r,R for right driving side
  - l,L for left driving side
  - Any other value (including NULL) will be considered as r
- Return columns on all overloads: seq, path_id, path_seq, start_vid, end_vid, node, edge, cost, agg_cost
- pgTap test equivalence with pgr_withPoints when K = 1 and the points are actual vertices on the graph
- Documentation of the new function
- Documentation on how to migrate to the new function



## Detailed Proposal
[Detailed Proposal in PDF format](https://docs.google.com/document/d/14K5eG-zDBQXwTwabHf-gHsdgBsdxkaW7sbdZEVBMOMY/edit?usp=sharing)

## Participants
|Title|GitHub Handle|Name|
|----|----|----|
|1st Mentor|[@krashish8](https://github.com/krashish8)|Ashish Kumar|
|2nd Mentor|[@cvvergara](https://github.com/cvvergara)|Vicky Vergara|
|Student Software Developer|[@Abhinj](https://github.com/Abhinj)|Abhinav Jain|

# Weekly Report And Plan
## Community Bonding Period (May 4 - May 28)
- Set up the development environment.
- Interact with mentors, introduce myself to the community, and actively participate in discussions.
- Get familiar with pgRouting’s development style. Understand expected coding, documentation, and testing standards set by pgRouting.
- Set up a wiki page to keep track of weekly progress.
- Make a branch in GSoC_pgRouting where I will push my weekly code.


## First Coding Period (May 29 - July 9)
### Week 1 (May 29 - Jun 4)
- Create new one-to-one renamed function
- Reuse and duplicate Code wherever possible
- Deeply study pgr_withPointsKSP


### Week 2 (Jun 5 - Jun 11)
- Create a basic skeleton for C, C++, SQL, and pgTap Tests
- Start creating the pgr_yen_withPoints() function


### Week 3 (Jun 12 - Jun 18)
-  Create C++ containers for passing SQL data to C++ containers for data processing
-  Refine the code

### Week 4 (Jun 19 - Jun 25)
- Creation of helper classes and wrappers
- Implementing different overloads
- Convert result from C++ containers to SQL data types for executing queries


### Week 5 (Jun 26 - Jul 2)
- Constructing example SQL queries using pgRouting Sample data
- Work on the submission as part of Mid Term Evaluation


### Week 6 (Jul 3 - Jul 9)
- Prepare User documentation
- Prepare a report for Mid Term Evaluation



## First Evaluation Period(July 10 - July 14)
- Submit a working pgr_yen_withPoints function with its documentation without pgTap tests

## Second Coding Period(July 14 - Aug 27)
### Week 7 (Jul 14 - Jul 22)
- Learn to create pgTap tests
- Bug fixing
- Prepare second coding period synopsis
- Work on the feedback provided from first evaluation

### Week 8 (Jul 23 - Jul 30)
- Testing against OpenStreetMap data
- Internal tests for “pgr_yen_withPoints”
- No server crash test
- pgTap Unit tests

### Week 9 (Jul 31 - Aug 6)
- Write meaningful pgTap tests for the function, equivalence with Dijkstra when k = 1 and for all edge cases and functionalities

### Week 10 (Aug 7 - Aug 13)
- Fix bugs in the unit test
- Create queries for documentation using pgRouting sample data


### Week 11 (Aug 14 - Aug 20)
- Verify Documentation
- Migration Documentation work

### Week 12 (Aug 21 - Aug 27)
- Verify documentation and migration documentation works Prepare final submission along with full documentation.

## Final Evaluation Period(Aug 28 - Sep 4)
- Prepare PR to main repository
- Prepare final report

# Log of Pull Requests

# Final Report