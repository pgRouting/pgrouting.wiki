# Table of Contents
- [Proposal](#proposal)
  - [Brief Description](#brief-description)
  - [State of the Project Before GSoC](#state-of-the-project-before-gsoc)
  - [Benefits to the Community](#benefits-to-the-community)
  - [Deliverables](#deliverables)
  - [Detailed Proposal](#detailed-proposal)
- [Participants](#participants)
- [Weekly Report and Plan](#weekly-report-and-plan)
  - [Pre-bonding period](#pre-bonding-period)
  - [Community Bonding Period (May 4 - May 28)](#community-bonding-period-may-4---may-28)
  - [First Coding Period (May 29 - July 10)](#first-coding-period-may-29---july-10)
    - [Week 1 (May 29 - Jun 4)](#week-1-may-29---jun-4)
    - [Week 2 (Jun 5 - Jun 11)](#week-2-jun-5---jun-11)
    - [Week 3 (Jun 12 - Jun 18)](#week-3-jun-12---jun-18)
    - [Week 4 (Jun 19 - Jun 25)](#week-4-jun-19---jun-25)
    - [Week 5 (Jun 26 - Jul 2)](#week-5-jun-26---jul-2)
    - [Week 6 (Jul 3 - Jul 9)](#week-6-jul-3---jul-9)
  - [First Evaluation Period (July 10 - July 14)](#first-evaluation-periodjuly-10---july-14)
  - [Second Coding Period (July 10 - Aug 21)](#second-coding-periodjuly-10---aug-21)
    - [Week 7 (Jul 10 - Jul 16)](#week-7-jul-10---jul-16)
    - [Week 8 (Jul 17 - Jul 23)](#week-8-jul-17---jul-23)
    - [Week 9 (Jul 24 - Aug 30)](#week-9-jul-24---aug-30)
    - [Week 10 (Jul 31 - Aug 6)](#week-10-jul-31---aug-6)
    - [Week 11 (Aug 7 - Aug 13)](#week-11-aug-7---aug-13)
    - [Week 12 (Aug 14 - Aug 20)](#week-12-aug-14---aug-20)
  - [Final Evaluation Period (Aug 28 - Sep 4)](#final-evaluation-periodaug-28---sep-4)
- [Log of Pull Requests](#log-of-pull-requests)
- [Final Report](#final-report)
# proposal
## Brief Description
The project aims to implement a new function called "pgr_dijkstraDD" that replaces the existing "pgr_drivingDistance" function. The new function will have all overloads,including single and multiple vertices as before. The function will return columns such as sequence, depth, start vertex ID, node, edge, cost, and aggregate cost for all overloads. The project will also include testing of the new function with pgTap Tests.Documentation for the new function and migration guides for users to switch to the new function will also be created.The Dijkstra’s Driving Distance algorithm is employed to extract all nodes that can be reached from the root node with cost of reaching not exceeding the given distance D. This algorithm is primarily based on Dijkstra's Algorithm.


## State of the Project Before GSoC
Signature of current pgr_drivingDistance function:
```
pgr_drivingDistance(Edges SQL, Root vid, distance, [directed])
pgr_drivingDistance(Edges SQL, Root vids, distance, [options])
options: [directed, equicost]
RETURNS SET OF (seq, [from_v,] node, edge, cost, agg_cost)
```
Currently the function does not have a depth column which tells the distance of a particular node from the root node.Signatures, Column names, and its contents are not consistent.Other than the above two stated points, the function “pgr_drivingDistance” is accurate, stable and gives correct results.

## Benefits to the Community

- It is one of the widely used functions from all the pgRouting functions.Because it operates on dijkstra function which is of utmost importance in the pgRouting library.
- Added extra Depth Column
- Postgres does not allow two functions with the same set of input parameters but with different output columns.
- While making changes to the function we don’t want to break other user’s code while it is in testing and is stable .So we make a renamed function side
by side ,so that it doesn’t affect the stable function.
- pgr_dijkstraDD is better because it uses the algorithm inventor’s name.
- Completing the project would make the name and structure of the function similar to other functions 
[https://docs.pgrouting.org/dev/en/pgr_primDD.html](https://docs.pgrouting.org/dev/en/pgr_primDD.html)
[https://docs.pgrouting.org/dev/en/pgr_kruskalDD.html](https://docs.pgrouting.org/dev/en/pgr_kruskalDD.html)
- Open source: “pgr_dijkstraDD” function is part of the open-source pgRouting extension, which means that it is free to use and can be customised by users to meet their specific needs.
- Adding this algorithm to pgRouting will result in more functionalities in pgRouting which will help the current and future users and developers to use and integrate it with other algorithms. 

## Deliverables
The deliverables at the end of the GSoC period are:- 
- Make and implement “pgr_dijkstraDD” function with all overloads:
➔ Single Vertex
➔ Multiple Vertices
- C, C++, SQL code related to that function
- Return columns on both the overloads:
Seq, depth, start_vid, node, edge, cost, agg_cost
- Return columns on all the overloads will be 
   seq,  path_id,  path_seq,  start_vid,  end_vid,  node,  edge,  cost,  agg_cost
- Basic pgTap Tests
- Full weekly report of evaluations
- Documentation of the new function


## Detailed Proposal
[Detailed Proposal in PDF format](https://drive.google.com/file/d/1H41zaM02c4SK9nj5W7--B2S3M_7Fd-eb/view?usp=sharing)

## Participants
|Title|GitHub Handle|Name|
|----|----|----|
|1st Mentor|[@shobhit162](https://github.com/shobhit162)|Shobhit Chaurasia|
|2nd Mentor|[@robe2](https://github.com/robe2)|Regina Obe|
|Student Software Developer|[@aryan1010](https://github.com/aryan1010)|Aryan Gupta|

# Weekly Report And Plan
## Pre-bonding-period
- [Task 1: Intent of application](https://github.com/pgRouting/GSoC-pgRouting/issues/268)
- [Task 2: Experience with GitHub & Git](https://github.com/aryan1010/GSoC-pgRouting/issues/2)
  - [Link for the PR](https://github.com/pgRouting/GSoC-pgRouting/pull/267)
- [Task 3: Build locally pgRouting](https://github.com/aryan1010/GSoC-pgRouting/issues/3)
- [Task 4: Get familiar with C++](https://github.com/aryan1010/GSoC-pgRouting/issues/4)
- [Task 5: Get familiar with pgRouting](https://github.com/aryan1010/GSoC-pgRouting/issues/5)

## Community Bonding Period (May 4 - May 28)
- I will engage with my mentors, participate more actively in discussions, and learn more about pgRouting.
- Learn the pgRouting coding style from Google C++ Style Guide
- Adopt the pgRouting-established standards for development, documentation, and testing.
- Set up the wiki page to keep track of weekly progress.

### Community Bonding report
- Introduced myself and my project in the soc mailing list [1] and requested feedback or suggestions on the project.
- Added the links to the wiki page and the public repository in the OSGeo Accepted Students' wiki page [2].
- Created my GSoC project wiki page in the pgrouting repository, where I will be regularly updating the weekly reports [3].
- Studied Google's GSoC students guide and the OSGeo's specific instructions.
- Met with the mentors and the core developer of pgRouting, to discuss the final name of the function in this project [4], some possible additional works.

## First Coding Period (May 29 - July 9)
### Week 1 (May 29 - Jun 4)
- Design “pgr_dijkstraDD” function
- Create the new single vertex renamed function
- Reuse and Duplicate Code when possible
- Understanding and getting deep into previous code (“pgr_drivingdistance”)

### Week 1 report
- **Report Mail** - [[SoC]](https://lists.osgeo.org/pipermail/soc/2023-June/005032.html), [[pgrouting-dev]](https://lists.osgeo.org/pipermail/pgrouting-dev/2023-June/002445.html)

- **What did I get done this week?**

  * Created a branch "aryan-2023" on GSoC-pgRouting repository.
  * Revised the functioning of algorithm and went through the related code again
  * Made a [PR](https://github.com/pgRouting/GSoC-pgRouting/pull/293) of adding my name to contributor list.
  * Studied the video: https://video.osgeo.org/w/qC7HNRU783f6aqpysigF87
  * With PR: https://github.com/pgRouting/pgrouting/pull/2521
  * Built pgRouting locally, tested it using the sample queries, and set up the development environment in preparation for coding.

- **What do I plan on doing next week?**

  * Catch up my week 1 work in week 2.
  * Create a basic structure for documentation, C, C++ and SQL.
  * Start developing the *pgr_drivingdistance() *function.

- **Am I blocked on anything?**

  * Nothing MAJOR

### Week 2 (Jun 5 - Jun 11)
- Design the detailed signature for the “pgr_dijkstraDD” function
- Make Basic Code skeleton of SQL,C and C++ files

### Week 2 report
- **Report Mail** - [[SoC]](https://lists.osgeo.org/pipermail/soc/2023-June/005042.html), [[pgrouting-dev]](https://lists.osgeo.org/pipermail/pgrouting-dev/2023-June/002450.html)

- **What did I get done this week?**

  * Made a WIKI page regarding run.sh and taptest.sh as suggested by Vicky ma’am.
  * https://github.com/pgRouting/pgrouting/wiki/Understanding-run.sh-and-taptests.sh
  * Added the extra column start_vid  to both single vertex and renamed the from_vid for multiple vertices to start_vid
  * Fixed corresponding docqueries and pgtap testcases.

- **What do I plan on doing next week?**

  * Catch up my week 1 work in week 2.
  * plan on adding the depth column with reference to  pgr_primDD/pgr_kruskalDD

- **Am I blocked on anything?**

  * Nothing MAJOR

### Week 3 (Jun 12 - Jun 18)
-  Create C++ containers for passing SQL data to C++ containers for data processing
-  Refine the code

### Week 3 report
- **Report Mail** - [[SoC]](https://lists.osgeo.org/pipermail/soc/2023-June/005048.html), [[pgrouting-dev]](https://lists.osgeo.org/pipermail/pgrouting-dev/2023-June/002453.html)

- **What did I get done this week?**

  * Fixed Dijkstra issue 729 from week 2
  * Reverted back the pgtap tests and the docqueries
  * Created new docqueries
  * Brought back the all previous functions due to the issue of backward compatibility.

- **What do I plan on doing next week?**

  * Catching up on week 3 pull request.
  * plan on adding the depth column with reference to  pgr_primDD/pgr_kruskalDD

- **Am I blocked on anything?**

  * Nothing MAJOR

### Week 4 (Jun 19 - Jun 25)
- Creation of helper class, wrappers. 
- Implementing Single vertex and Multiple Vertices
- Test against OSM data
- Make sure the eros are properly handled

### Week 4 report
- **Report Mail** - [[SoC]](https://lists.osgeo.org/pipermail/soc/2023-June/005058.html), [[pgrouting-dev]](https://lists.osgeo.org/pipermail/pgrouting-dev/2023-June/002460.html)

- **What did I get done this week?**

  * Read the whole code of prim_dd and kruskal_dd and tried to understand the working
  * Added a new structure path_rtdd
  * made some new v4 files
  * adjusted function names according to the new files

- **What do I plan on doing next week?**

  * Catching up on week 3 pull request.
  * plan on adding the depth column with reference to  pgr_primDD/pgr_kruskalDD

- **Am I blocked on anything?**

  *  think i need more info on the path structures i.e. basepath_ssec.cpp and basepath_ssec.hpp .It would be very helpful to everyone as all functions need it.

### Week 5 (Jun 26 - Jul 2)
- Write appropriate queries using the pgRouting documentation's sample data.
- Work on the submissions required as part of the first evaluation.

### Week 5 report
- **Report Mail** - [[SoC]](https://lists.osgeo.org/pipermail/soc/2023-July/005065.html), [[pgrouting-dev]](https://lists.osgeo.org/pipermail/pgrouting-dev/2023-July/002463.html)

- **What did I get done this week?**

  * Read  and understood depth_first_search function from pgr_mst.hpp and prim_dd trying to understand the flow of programs. 
  * Fixed the docqueries (according to the new one i made)
  * adjusted function names according to the new files

- **What do I plan on doing next week?**

  * Catching up on week 5 pull request issues.
  * Updating the v4drivingDist.hpp and v4drivedist_driver.cpp with the help of  pgr_mst.hpp and pgr_prim.hpplDD
  * Add Depth Column 

- **Am I blocked on anything?**

  * Nothing major

### Week 6 (Jul 3 - Jul 9)
- Prepare user documentation.
- Prepare a report for the first evaluation

### Week 6 report
- **Report Mail** - [[SoC]](https://lists.osgeo.org/pipermail/soc/2023-July/005072.html), [[pgrouting-dev]](https://lists.osgeo.org/pipermail/pgrouting-dev/2023-July/002467.html)

- **What did I get done this week?**

  * Added the depth column to the pgr_drivingdistance function
  * Used the path type = Mst_rt (it has depth in it ) for passing the tuples
  * Used boost:depth_first_search function for the returning depth
  * The function is working and returning all the columns

- **What do I plan on doing next week?**

  * Catching up on week 6 pull request issues.
  * Do the changes suggested by @vicky ,that includes
  * Fixing all the pgtap testcases till now (except one )
  * Fixing all the docqueries till now
  * Removing the extraneous v4 files and combining them with the old files

- **Am I blocked on anything?**

  * Nothing major

## First Evaluation Period(July 10 - July 14)
-  Submit a working pgr_dijsktraDD( ) function with its documentation (without pgTap tests)

## Second Coding Period(July 10 - Aug 20)
### Week 7 (Jul 10 - Jul 16)
- Work on the feedback provided from the first evaluation.
- Bug fixing.
- Preparing second coding period Synopsis

### Week 7 report
- **Report Mail** - [[SoC]](https://lists.osgeo.org/pipermail/soc/2023-July/005078.html), [[pgrouting-dev]](https://lists.osgeo.org/pipermail/pgrouting-dev/2023-July/002472.html)

- **What did I get done this week?**

  * Did the changes suggested by @vicky ,that includes
  * Fixed all the pgtap testcases till now (except one )
  * Fixed all the docqueries till now
  * Removed the extraneous v4 files and combining them with the old files

- **What do I plan on doing next week?**

  * Catching up on week 7 pull request issues.
  * Fix the issue_519 [pgtap] and optimise the hpp file
  * Fix the documentation of pgr_drivingdistance 

- **Am I blocked on anything?**

  * Nothing major

### Week 8 (Jul 17 - Jul 23)
- Internal tests for “pgr_dijkstraDD”
- No server crash test
- pgTap Unit tests

### Week 8 report
- **Report Mail** - [[SoC]](https://lists.osgeo.org/pipermail/soc/2023-July/005089.html), [[pgrouting-dev]](https://lists.osgeo.org/pipermail/pgrouting-dev/2023-July/002478.html)

- **What did I get done this week?**

  * Fixed the pgtap test cases
  * Code Linting done 
  * Signature fixed (was not in alphabetical order)

- **What do I plan on doing next week?**

  * Update the function documentation and migration documentation.
  * Fix the pgtap testcases 

- **Am I blocked on anything?**

  * Nothing major

### Week 9 (Jul 24 - Aug 30)
- Create queries and results for documentation using the pgRouting sample data.

### Week 9 report
- **Report Mail** - [[SoC]](https://lists.osgeo.org/pipermail/soc/2023-July/005094.html), [[pgrouting-dev]](https://lists.osgeo.org/pipermail/pgrouting-dev/2023-July/002481.html)

- **What did I get done this week?**

  * Fixed the pgtap test cases (not the update test)[pgtap tests after the update failing]
  * Made the migration Documentation for the pgr_drivingdistance
  * Updated the documentation of the function pgr_drivingdistance

- **What do I plan on doing next week?**

  * Fix the update test
  * Follow up on the week ninth's pull request

- **Am I blocked on anything?**

  * Nothing major

### Week 10 (Jul 31 - Aug 6)
- Creating Documentation on Migrating thenew function

### Week 10 report
- **Report Mail** - [[SoC]](https://lists.osgeo.org/pipermail/soc/2023-August/005100.html), [[pgrouting-dev]](https://lists.osgeo.org/pipermail/pgrouting-dev/2023-August/002485.html)

- **What did I get done this week?**

   * Learnt and Implemented:
      * cherry-pick
      * created a tag [1]
      * rebase and resolve conflicting code [2]
   * Watched twitch video by Vicky to learn how to prepare for a PR.
   * Fixed the build update extension file

- **What do I plan on doing next week?**

   * Meeting with mentors.
   * Start preparing for PR to the main repo.

- **Am I blocked on anything?**

  * Nothing major

### Week 11 (Aug 7 - Aug 13)
- Fix all the bugs/problems and documentation details.
- Wiki Page

### Week 11 report
- **Report Mail** - [[SoC]](https://lists.osgeo.org/pipermail/soc/2023-August/005107.html), [[pgrouting-dev]](https://lists.osgeo.org/pipermail/pgrouting-dev/2023-August/002495.html)

- **What did I get done this week?**

  * Attended meet with vicky on pgr_drivingdistance function
  * Attended meet with vicky on pgr_withpointsksp function
  * Attended meet with vicky on pgr_ksp function
  * Attended meet with vicky on pgr_withpointsdd function
  * removed redundant v4 files
  * fixed issue_1152 pgtap
  * worked on adding depth column on hpp file

- **What do I plan on doing next week?**

  * Meeting with mentors.
  * Start preparing for PR to the main repo.
  * finishing adding the depth column and hence getting pgtap update test working

- **Am I blocked on anything?**

  * Nothing major

### Week 12 (Aug 14 - Aug 20)
- Verify documentation and migration documentation works Prepare final submission along with full documentation.

### Week 12 report
- **Report Mail** - [[SoC]](https://lists.osgeo.org/pipermail/soc/2023-August/005121.html), [[pgrouting-dev]](https://lists.osgeo.org/pipermail/pgrouting-dev/2023-August/002501.html)

- **What did I get done this week?**

  * Updated the migration queries and result
  * Updated the release notes and NEWS
  * Rebase my code with nice commit log and merged into develop-try1 for practicing
  * Created final Pull Request to the pgrouting develop branch

- **Am I blocked on anything?**

  * Nothing major

## Final Evaluation Period(Aug 28 - Sep 4)
-  Submit the complete project with all the required functions, documentation and unit tests.

# Log of Pull Requests
| Pull Request | Description | Date | Status |
| ------------ | ----------- | ---- | ------ |
| [#293](https://github.com/pgRouting/GSoC-pgRouting/pull/293) |  GSoC-2023 Week-01: pgr_drivingdistance | June 5th, 2023 | Merged |
| [#296](https://github.com/pgRouting/GSoC-pgRouting/pull/296) |  GSoC-2023 Week-02: pgr_drivingdistance | June 11th, 2023 | Merged |
| [#305](https://github.com/pgRouting/GSoC-pgRouting/pull/305) |  GSoC-2023 Week-03: pgr_drivingdistance | June 18th, 2023 | Merged |
| [#310](https://github.com/pgRouting/GSoC-pgRouting/pull/310) |  GSoC-2023 Week-04: pgr_drivingdistance | June 25th, 2023 | Merged |
| [#311](https://github.com/pgRouting/GSoC-pgRouting/pull/311) |  GSoC-2023 Week-05: pgr_drivingdistance | July  1st, 2023 | Merged |
| [#315](https://github.com/pgRouting/GSoC-pgRouting/pull/315) |  GSoC-2023 Week-06: pgr_drivingdistance | July  8th, 2023 | Merged |
| [#321](https://github.com/pgRouting/GSoC-pgRouting/pull/321) |  GSoC-2023 Week-07: pgr_drivingdistance | July 15th, 2023 | Merged |
| [#329](https://github.com/pgRouting/GSoC-pgRouting/pull/329) |  GSoC-2023 Week-08: pgr_drivingdistance | July 22th, 2023 | Merged |
| [#331](https://github.com/pgRouting/GSoC-pgRouting/pull/331) |  GSoC-2023 Week-09: pgr_drivingdistance | July 29th, 2023 | Merged |
| [#334](https://github.com/pgRouting/GSoC-pgRouting/pull/334) |  GSoC-2023 Week-10: pgr_drivingdistance | August 6th,2023 | Merged |
| [#338](https://github.com/pgRouting/GSoC-pgRouting/pull/338) |  GSoC-2023 Week-11: pgr_drivingdistance | August 13th,2023| Merged |
| [#344](https://github.com/pgRouting/GSoC-pgRouting/pull/344) |  GSoC-2023 Week-12: pgr_drivingdistance | August 20th,2023| Merged |
| [#2548](https://github.com/pgRouting/pgrouting/pull/2548)    |  Final Pull Request to Develop branch   | August 25th,2023| Merged |
# Final Report

Hello everyone,

I'm happy to give my final report, which includes a summary of the work I did throughout the past twelve weeks of GSoC. This time has been an amazing experience that has given me many opportunity to learn while working with the pgRouting community and mentors. The study follows the recommendations made by [Google](https://developers.google.com/open-source/gsoc/help/work-product) and
[OSGeo GSoC Admins](https://lists.osgeo.org/pipermail/soc/2023-August/005114.html).

1. (a) **Title**: Implementing Dijkstra’s Driving distance Function and its migration for pgRouting <br>
   (b) **Organization**: pgRouting under OSGeo

2. **Abstract**:
This project aims to enhance the functionality of the pgr_drivingdistance
function in pgRouting adding a result column and normalizing the output. And all overloads will
be implemented (Single vertex & Multiple vertices).

The Dijkstra’s Driving Distance algorithm is employed to extract all nodes that can
be reached from the root node with cost of reaching not exceeding the given
distance D. This algorithm is primarily based on Dijkstra's Algorithm.

The final outcome is as follows:

 - The function signatures have changed, incorporating new columns in the new signatures.
 - HERE IMPORTANT TO NOTE THAT -All the changes according to proposal are done and all the tests are passing except the Update test for the drivingdistance


3. **The state of the art before GSoC:**

 - The function did not have a depth column which tells the distance of a particular node from the root node.
 - Signatures, Column names, and its contents were not consistent.

Previous Signature:
```
pgr_drivingDistance(Edges SQL, Root vid, distance, [directed])
pgr_drivingDistance(Edges SQL, Root vids, distance, [options])
options: [directed, equicost]
RETURNS SET OF (seq, [from_v,] node, edge, cost, agg_cost)
```

4. **The addition (added value) that your project brought to the software:**

The deliverables include code, documentation, documentation tests, and the
pgTAP tests of pgr_drivingdistance function:

Current Signature:
```pgr_drivingDistance(Edges SQL, Root vid, distance, [directed])
pgr_drivingDistance(Edges SQL, Root vids, distance, [options])
options: [directed, equicost]
RETURNS SET OF (seq, depth, start_vid, node, edge, cost, agg_cost)
```
Standardize the output by adding a column to make the returns including the
depth of node, so that it has a unified output with other DD functions and
expand the usability of the function. Return columns on all overloads:

   - Before: seq, [start_vid], node, edge, cost, agg_cost
   - After: seq, depth, start_vid, node, edge, cost, agg_cost

Improve documentation on how to migrate to new features, making it easy for
users and other developers to adapt to the new overloaded function.

5. **Potential Future Work:**

Fixes can be applied for the failing of Update test for the pgr_drivingdistance function

Specifically, it would be beneficial to add an optional parameter
'equicost' to the pgr_kruskalDD and pgr_primDD functions, similar to other
DD functions. This addition would enhance the functionality and consistency
across these functions.

6. **Links**:

   - **Tag:**
      - pgr_drivingdistance (2023-aryan-drivingdistance-overloads):
      https://github.com/pgRouting/GSoC-pgRouting/releases/tag/2023-aryan-drivingdistance-overloads

   - **Pull Request**
      - Final Pull Request: Modifying pgr_drivingdistance:
      https://github.com/pgRouting/pgrouting/pull/2548
      - Intermediate weekly Pull Requests created in GSoC-pgRouting
      repository:
      https://github.com/pgRouting/GSoC-pgRouting/pulls?q=is%3Apr+is%3Aclosed+author%3Aaryan1010

   - **Wiki Page:**
      - https://github.com/pgRouting/pgrouting/wiki/GSoC-2023-Implementing-Dijkstra%E2%80%99s-Driving-distance-Function-and-its-migration


7. **Image**:

   - Example image:
   https://docs.google.com/presentation/d/1mbdDV_fZr7VaxjbpBEQA-oq9I3FxdE_X6tLjSYlcUNM/edit#slide=id.g13ca40d287b_0_45

I feel incredibly fortunate to have gotten the chance to participate in the GSoC and OSGeo communities. My knowledge and talents from this wonderful time are priceless assets that will surely direct my future growth efforts. I feel enormous satisfaction in knowing that my programming has the ability to benefit the community. I want to sincerely thank everyone who has provided their steadfast support and wisdom. Here's to the effectiveness of teamwork and shared learning! I'm so grateful to you all!

Thanks and Regards,

Aryan Gupta

# References
- [pgr_primDD — pgRouting Manual (3.6-dev)](https://docs.pgrouting.org/dev/en/pgr_primDD.html)
- [pgr_kruskalDD — pgRouting Manual (3.6-dev)](https://docs.pgrouting.org/dev/en/pgr_kruskalDD.html)
- [pgr_drivingDistance — pgRouting Manual (3.6-dev)](https://docs.pgrouting.org/dev/en/pgr_drivingDistance.html)
- [pgr_withPointsDD - Proposed — pgRouting Manual (3.6-dev)](https://docs.pgrouting.org/dev/en/pgr_withPointsDD.html#edges-sql)
- [Sample Data — pgRouting Manual (3.6-dev)](https://docs.pgrouting.org/dev/en/sampledata.html#sample-data)


