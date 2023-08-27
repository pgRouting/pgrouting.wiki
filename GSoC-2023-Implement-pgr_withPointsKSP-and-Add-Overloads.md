# Table of Contents
- [Proposal](#proposal)
  - [Brief Description](#brief-description)
  - [State of the Project Before GSoC](#state-of-the-project-before-gsoc)
  - [Benefits to the Community](#benefits-to-the-community)
  - [Deliverables](#deliverables)
  - [Detailed Proposal](#detailed-proposal)
- [Participants](#participants)
- [Weekly Report and Plan](#weekly-report-and-plan)
  - [Community Bonding Period (May 4 - May 28)](#community-bonding-period-may-4---may-28)
  - [First Coding Period (May 29 - July 9)](#first-coding-period-may-29---july-9)
    - [Week 1 (May 29 - Jun 4)](#week-1-may-29---jun-4)
    - [Week 2 (Jun 5 - Jun 11)](#week-2-jun-5---jun-11)
    - [Week 3 (Jun 12 - Jun 18)](#week-3-jun-12---jun-18)
    - [Week 4 (Jun 19 - Jun 25)](#week-4-jun-19---jun-25)
    - [Week 5 (Jun 26 - Jul 2)](#week-5-jun-26---jul-2)
    - [Week 6 (Jul 3 - Jul 9)](#week-6-jul-3---jul-9)
  - [First Evaluation Period(July 10 - July 14)](#first-evaluation-periodjuly-10---july-14)
  - [Second Coding Period(July 14 - Aug 27)](#second-coding-periodjuly-14---aug-27)
    - [Week 7 (Jul 14 - Jul 16)](#week-7-jul-14---jul-16)
    - [Week 8 (Jul 17 - Jul 23)](#week-8-jul-17---jul-23)
    - [Week 9 (Jul 24 - Jul 30)](#week-9-jul-24---jul-30)
    - [Week 10 (Jul 31 - Aug 6)](#week-10-jul-31---aug-6)
    - [Week 11 (Aug 7 - Aug 13)](#week-11-aug-7---aug-13)
    - [Week 12 (Aug 14 - Aug 20)](#week-12-aug-14---aug-20)
  - [Final Evaluation Period(Aug 21 - Aug 28)](#final-evaluation-periodaug-21---aug-28)
- [Log of Pull Requests](#log-of-pull-requests)
- [Final Report](#final-report)
- [References](#references)
# Proposal
## Brief Description
The project aims implement pgr_withPointsKSP and all its overloads.<br>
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
-Introduce myself to the community, interact with mentors, and actively get involved in the discussion.
-Setting up the Development Environment
-Develop a better understanding of PostgreSQL, PostGIS and how they interact with pgRouting.
-Set up the wiki page to keep track of weekly progress.

### Report
- Introductory mail [[SoC]](https://lists.osgeo.org/pipermail/soc/2023-May/005007.html), [[pgRouting-dev]](https://lists.osgeo.org/pipermail/pgrouting-dev/2023-May/002434.html)
- Community Bonding Period Report [[SoC]](https://lists.osgeo.org/pipermail/soc/2023-May/005024.html), [[pgRouting-dev]](https://lists.osgeo.org/pipermail/pgrouting-dev/2023-May/002440.html)

## First Coding Period (May 29 - July 9)
### Week 1 (May 29 - Jun 4)
- Create new one-to-one renamed function
- Reuse and duplicate Code wherever possible
- Deeply study pgr_withPointsKSP
### Week 1 Report
**Report Mail -** [[SoC]](https://lists.osgeo.org/pipermail/soc/2023-June/005031.html), [[pgRouting-dev]](https://lists.osgeo.org/pipermail/pgrouting-dev/2023-June/002443.html)

**What did I get done this week?**
- Created a branch where i will be working.
- Tasks in the issue [#289](https://github.com/pgRouting/GSoC-pgRouting/issues/289)
- Understand the working of the function and its calls.
- Added my name in contributor's list and Made a PR.

**Plans for the next week:-**
- Will try to replicate what vicky did in [this](https://video.osgeo.org/w/qC7HNRU783f6aqpysigF87) for pgr_kspWithPoints.
- Start standardizing columns of the function

**Am I blocked on anything?**
- No, Currently I am not blocked to anything.

### Week 2 (Jun 5 - Jun 11)
- Create a basic skeleton for C, C++, SQL, and pgTap Tests

### Week 2 Report
**Report Mail -** [[SoC]](https://lists.osgeo.org/pipermail/soc/2023-June/005038.html), [[pgRouting-dev]](https://lists.osgeo.org/pipermail/pgrouting-dev/2023-June/002448.html)

**What did I get done this week?**
- Watch Twitch about the simplification of bdAstar.
- Tried to simplify the withPoints_ksp function similar to dijkstra but getting errors in github actions.

**Plans for the next week:-**
- Will resolve the issues facing during week 2.
- Standardise the output columns.

**Am I blocked on anything?**
- No, Currently I am not blocked to anything.

### Week 3 (Jun 12 - Jun 18)
-  Create C++ containers for passing SQL data to C++ containers for data processing
-  Refine the code

### Week 3 Report
**Report Mail -** [[SoC]](https://lists.osgeo.org/pipermail/soc/2023-June/005049.html), [[pgRouting-dev]](https://lists.osgeo.org/pipermail/pgrouting-dev/2023-June/002454.html)

**What did I get done this week?**
- Had a meeting with mentors and identified a new function signature, which can be found [#300](https://github.com/pgRouting/GSoC-pgRouting/issues/300)
- Standardised the output columns of withPointsKSP

**Plans for the next week:-**
- I will start testing my implemented function and backward compatibility

**Am I blocked on anything?**
- As my sister's wedding draws near, my focus and dedication will be centered around this occasion. However, rest assured that I am committed to reclaiming and fulfilling my work obligations in the forthcoming weeks.

### Week 4 (Jun 19 - Jun 25)
**Report Mail -** [[SoC]](https://lists.osgeo.org/pipermail/soc/2023-June/005054.html), [[pgRouting-dev]](https://lists.osgeo.org/pipermail/pgrouting-dev/2023-June/002457.html)

**What did I get done this week?**
- Removed unused code
- Worked on Backward compatibility

**Plans for the next week:-**
- Catch up on my week 4 work.
- Fix pgtap cases.

**Am I blocked on anything?**
- Sister's Wedding


### Week 5 (Jun 26 - Jul 2)
**Report Mail -** [[SoC]](https://lists.osgeo.org/pipermail/soc/2023-July/005066.html), [[pgRouting-dev]](https://lists.osgeo.org/pipermail/pgrouting-dev/2023-July/002464.html)

**What did I get done this week?**
- Bug fixes in output columns
- Some testing with doc queries

**Plans for the next week:-**
- Catch up on my week 5 work.
- Will start working on documentation.
- pgtap test cases 


**Am I blocked on anything?**
I currently do not have any blocking issues and can proceed with my tasks smoothly.


### Week 6 (Jul 3 - Jul 9)
**Report Mail -** [[SoC]](https://lists.osgeo.org/pipermail/soc/2023-July/005070.html), [[pgRouting-dev]](https://lists.osgeo.org/pipermail/pgrouting-dev/2023-July/002466.html)

**What did I get done this week?**
- added more docqueries
- worked on feedback provided by vicky

**Plans for the next week:-**
- Catch up on my week 6 work.
- Have to more work on feed provided by vicky


**Am I blocked on anything?**
I currently do not have any blocking issues and can proceed with my tasks smoothly.




## First Evaluation Period(July 10 - July 14)
- Submit a working pgr_yen_withPoints function with its documentation without pgTap tests

## Second Coding Period(July 14 - Aug 27)
### Week 7 (Jul 14 - Jul 16)
**Report Mail -** [[SoC]](https://lists.osgeo.org/pipermail/soc/2023-July/005080.html), [[pgRouting-dev]](https://lists.osgeo.org/pipermail/pgrouting-dev/2023-July/002473.html)

**What did I get done this week?**
- Discussed the meaning of `driving side` with mentors and other GSoC students.
- Updated old Code for backward compatibility
- Updated Docqueries for newer function
- Changed SQL functions to v4

**Plans for the next week:-**
- Work on feedback.
- Fixing pgTap cases and docqueries

### Week 8 (Jul 17 - Jul 23)
**Report Mail -** [[SoC]](https://lists.osgeo.org/pipermail/soc/2023-July/005086.html), [[pgRouting-dev]](https://lists.osgeo.org/pipermail/pgrouting-dev/2023-July/002477.html)

**What did I get done this week?**
- Inner_query and types_check are passing for v3.6
- resolved linting and signature errors
- Involved in the discussion for `driving_side`

**Plans for the next week:-**
- Will work on pgtap tests to pass on every version of pgrouting.
- Validating parameters according to discussion.

### Week 9 (Jul 24 - Jul 30)
**Report Mail -** [[SoC]](https://lists.osgeo.org/pipermail/soc/2023-July/005096.html), [[pgRouting-dev]](https://lists.osgeo.org/pipermail/pgrouting-dev/2023-July/002482.html)

**What did I get done this week?**
- Validating parameters according to discussion[1].
- Work according to the issue[2]
- Updated User and migration documentation

**What do I plan on doing next week?**
- Meeting with mentors.
- Working on update tests


### Week 10 (Jul 31 - Aug 6)
**Report Mail -** [[SoC]](https://lists.osgeo.org/pipermail/soc/2023-August/005101.html), [[pgRouting-dev]](https://lists.osgeo.org/pipermail/pgrouting-dev/2023-August/002486.html)

**What did I get done this week?**
- Now tests pgTap passes for v3.1.3.
- Created a tag on my forked repo[1].
- Update test passes. Latest can be  [2] and previous on [3].

**What do I plan on doing next week?**
- Start preparing PR to main repository.


### Week 11 (Aug 7 - Aug 13)
**Report Mail -** [[SoC]](https://lists.osgeo.org/pipermail/soc/2023-August/005109.html), [[pgRouting-dev]](https://lists.osgeo.org/pipermail/pgrouting-dev/2023-August/002496.html)

**What did I get done this week?**
- Changes Suggested by vicky
- Removed old driver file
- Minor Changes in Migration queries
- Practiced Rebase[1].

**What do I plan on doing next week?**
- Meeting with mentors
- Rebase to main repository

### Week 12 (Aug 14 - Aug 20)
**Report Mail -** [[SoC]](https://lists.osgeo.org/pipermail/soc/2023-August/005109.html), [[pgRouting-dev]](https://lists.osgeo.org/pipermail/pgrouting-dev/2023-August/002496.html)

**What did I get done this week?**
- Modifying code with vicky's suggestion.
- Updating v3.6 release note and NEWS.
- Rebase my code.

## Final Evaluation Period(Aug 21 - Aug 28)
- Prepare PR to main repository
- Prepare final report

# Log of Pull Requests

[Link to all the Pull Requests I made in GSoC-pgRouting repository for GSoC 2023](https://github.com/pgRouting/GSoC-pgRouting/pulls?q=is%3Apr+author%3Asquarege)

| Pull Request | Description | Date | Status |
| ------------ | ----------- | ---- | ------ |
| [#2545](https://github.com/pgRouting/pgrouting/pull/2545) |  GSoC-2023: Modifying - withpointsdd - supplement | Aug 22th, 2023 | Merged |
| [#2544](https://github.com/pgRouting/pgrouting/pull/2544) |  GSoC-2023: Modifying - withpointsdd | Aug 21th, 2023 | Merged |
| [#350](https://github.com/pgRouting/GSoC-pgRouting/pull/350) |  GSoC-2023: Yige Huang Week 12 | Aug 20th, 2023 | Merged |
| [#341](https://github.com/pgRouting/GSoC-pgRouting/pull/341) |  GSoC-2023: Yige Huang Week 11 | Aug 13td, 2023 | Merged |
| [#335](https://github.com/pgRouting/GSoC-pgRouting/pull/335) |  GSoC-2023: Yige Huang Week 10 | Aug 7th, 2023 | Merged |
| [#332](https://github.com/pgRouting/GSoC-pgRouting/pull/332) |  GSoC-2023: Yige Huang Week 9 | July 31st, 2023 | Merged |
| [#325](https://github.com/pgRouting/GSoC-pgRouting/pull/325) |  GSoC-2023: Yige Huang Week 8 | July 23rd, 2023 | Merged |
| [#324](https://github.com/pgRouting/GSoC-pgRouting/pull/324) |  GSoC-2023: Yige Huang Week 7 | July 16st, 2023 | Merged |
| [#318](https://github.com/pgRouting/GSoC-pgRouting/pull/318) |  GSoC-2023: Yige Huang Week 6 | July 8th, 2023 | Merged |
| [#313](https://github.com/pgRouting/GSoC-pgRouting/pull/313) |  GSoC-2023: Yige Huang Week 5 | July 1st, 2023 | Merged |
| [#309](https://github.com/pgRouting/GSoC-pgRouting/pull/309) |  GSoC-2023: Yige Huang Week 4 | July 24th, 2023 | Merged |
| [#303](https://github.com/pgRouting/GSoC-pgRouting/pull/303) |  GSoC-2023: Yige Huang Week 3 | July 15th, 2023 | Merged |
| [#299](https://github.com/pgRouting/GSoC-pgRouting/pull/299) |  GSoC-2023: Yige Huang Week 2 | June 9th, 2023 | Merged |
| [#291](https://github.com/pgRouting/GSoC-pgRouting/pull/291) |  GSoC-2023: Yige Huang Week 1 | June 4th, 2023 | Merged |
| [#278](https://github.com/pgRouting/GSoC-pgRouting/pull/278) |  Task 2: Experience with GitHub & Git | March 23th, 2022 | GSoC Task Pull Request - Not to Merge |

# Final Report
**Report Mail -** [[SoC]](https://lists.osgeo.org/pipermail/soc/2023-August/005124.html), [[pgRouting-dev]](https://lists.osgeo.org/pipermail/pgrouting-dev/2023-August/002504.html)

Hello everyone,
As GSoC comes to a close, I am pleased to present my final report
summarizing the work I have accomplished over the past twelve weeks. This
period has been an incredible experience, providing me with valuable
learning opportunities while collaborating with the pgRouting community and
mentors. The report adheres to the guidelines outlined by Google[1] and
OSGeo GSoC Admins[2].

1. (a) **Title**: Implement pgr_withPointsKSP function and Add Overloads
   (b) **Organization**: pgRouting under OSGeo

2. **Abstract**: This project aims to enhance the functionality of the
pgr_withPointsKSP function in pgRouting by making the ‘driver_side’
parameter compulsory, standardizing the result columns according to
Dijkstra function, and adding all overloads like one-to-many, many-to-one,
many to many and combinations.

Yen's algorithm computes single-source K-shortest loopless paths for a
graph with non-negative edge cost. It employs any shortest path algorithm
to find the best path, then proceeds to find K − 1 deviations of the best
path. Sometimes the applications work “on the fly” starting from a location
that is not a vertex in the graph. Those locations, in pgRouting, are
called points of interest.So this function will modify the graph to include
these points of interest and, using Yen’s Algorithm find K Shortest
Paths(KSP).

During the project, after discussions, the expectations for this function
were somewhat different from the original proposal. The final outcome is as
follows:


   - The function signatures have changed, incorporating new columns in the
   new signatures.
   - The function primarily caters to driving cases, hence the
   `driver_side` parameter has transitioned from optional to mandatory.
   Moreover, the valid values for this parameter differ for directed and
   undirected graphs.


3. **The state of the art before GSoC**:

Signature of current pgr_withPointsKSP function:

   - Only one-to-one overload exists
   - The driving_side parameter is optional
   - The default value of `driving_side` is `b`


Results of current pgr_withPointsKSP function:

   - `start_vid` and `end_vid` columns don’t exist

4. **The addition (added value) that your project brought to the software**:

The deliverables include code, documentation, documentation tests, and the
pgTAP tests of the pgr_withPointsKSP function:


   - In one-to-one overload, the function signatures have been modified:

      - The **driving_side** parameter now is compulsory.
      - Valid values differ for directed and undirected graphs.
      - Does not have a default value.
      - In a directed graph, valid values are [r, R, l, L]
      - In an undirected graph, valid values are [b, B]
      - Standardize the output by adding columns like `start_vid` and
      `‘nd_vid` to make the return columns similar to that of Dijkstra, hence
      increasing the usability of the function.

   - Adding more proposed functions:

      - `pgr_withPointsKSP (One to Many)`
      - `pgr_withPointsKSP (Many to One)`
      - `pgr_withPointsKSP (Many to Many)`
      - `pgr_withPointsKSP (Combinations)`

   - Return columns on all overloads:

      - Before: `seq, path_id, path_seq, node, edge, cost, agg_cost`
      - After: `seq, path_id, path_seq, start_vid, end_vid, node, edge, cost, agg_cost`

Improve documentation on how to migrate to new features, making it easy for
users and other developers to adapt to the new overloaded function.

5. **Potential Future Work**:

The work on the pgr_withPointsKSP function has already been completed.
However, in line with the goal of standardizing similar functions, the
signatures of other relevant functions can also be improved.

6. **Links**:


   - Tag:
   https://github.com/pgRouting/GSoC-pgRouting/releases/tag/2023-abhinj-withPointsKSP-overloads
   - Pull Request:
      - Final Pull Request: https://github.com/pgRouting/pgrouting/pull/2546
      - Intermediate weekly Pull Requests created in GSoC-pgRouting
      repository:
      https://github.com/pgRouting/GSoC-pgRouting/pulls?q=is%3Apr+is%3Aclosed+label%3AAbhinj-2023
      - Wiki Page:
      https://github.com/pgRouting/pgrouting/wiki/GSoC-2023-Implement-pgr_withPointsKSP-and-Add-Overloads

7. **Image**:


   - Example image:
   https://docs.google.com/https://lists.osgeo.org/pipermail/soc/2023-August/005114.htmlpresentation/d/1pFb62mAvWLQsvADJGzPxWSU8-k5z9UrTnImotis6cRA/edit?usp=sharing
   <https://docs.google.com/presentation/d/1pFb62mAvWLQsvADJGzPxWSU8-k5z9UrTnImotis6cRA/edit?usp=sharing>



I am thrilled to be a part of the incredible GSoC and OSGeo communities.
This experience has been tremendously valuable. It would bring me immense
joy to see my code benefit the community. Lastly, thank you everyone for
the supports!

Thanks and Regards,

Abhinav Jain

[1] https://developers.google.com/open-source/gsoc/help/work-product

[2] https://lists.osgeo.org/pipermail/soc/2023-August/005114.html


# References
- [pgr_dijkstra — pgRouting Manual (3.6-dev)](https://docs.pgrouting.org/dev/en/pgr_dijkstra.html)
- [pgr_withPoints — pgRouting Manual (3.6-dev)](https://docs.pgrouting.org/dev/en/pgr_withPoints.html)
- [pgr_KSP — pgRouting Manual (3.6-dev)](https://docs.pgrouting.org/dev/en/pgr_KSP.html)
- [pgr_withPointsKSP - Proposed — pgRouting Manual (3.6-dev)](https://docs.pgrouting.org/dev/en/pgr_withPointsKSP.html)
- [Sample Data — pgRouting Manual (3.6-dev)](https://docs.pgrouting.org/dev/en/sampledata.html#sample-data)