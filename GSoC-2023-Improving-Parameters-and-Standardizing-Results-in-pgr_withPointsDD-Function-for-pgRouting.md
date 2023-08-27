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
  - [Second Coding Period(July 14 - Aug 21)](#Second-Coding-PeriodJuly-14---Aug-21)
    - [Week 7 (Jul 14 - Jul 16)](#Week-7-Jul-14---Jul-16)
    - [Week 8 (Jul 17 - Jul 23)](#Week-8-Jul-17---Jul-23)
    - [Week 9 (Jul 24 - Jul 30)](#Week-9-Jul-24---Jul-30)
    - [Week 10 (Jul 31 - Aug 6)](#Week-10-Jul-31---Aug-6)
    - [Week 11 (Aug 7 - Aug 13)](#Week-11-Aug-7---Aug-13)
    - [Week 12 (Aug 14 - Aug 20)](#Week-12-Aug-14---Aug-20)
  - [Final Evaluation Period(Aug 21 - 28)](#Final-Evaluation-PeriodAug-21---28)
- [Log of Pull Requests](#Log-of-Pull-Requests)
- [Slides](#Slides)
- [Final Report](#Final-Report)
- [Pre-Bonding Period](#Pre-Bonding-Period-Mar-22---Apr-4)
- [References](#References)
# proposal
## Brief Description
This project aims to enhance the functionality of the pgr_withPointsDD function in pgRouting  by improving the 'driver_side' optional parameter, adding a result column and normalizing the output. And all overloads will be implemented(Single vertex & Multiple vertices).
The pgr_withPointsDD function modifies the graph to include points and using Dijkstra algorithm, extracts all the nodes and points that have costs less than or equal to the value from the starting point. The edges extracted will conform to the corresponding spanning tree.

## State of the Project Before GSoC
Signature of current pgr_withPointsDD function:
```
pgr_withPointsDD(Edges SQL, Points SQL, root vid, distance, [options A])
pgr_withPointsDD(Edges SQL, Points SQL, root vids, distance, [options B])
options A: [directed, driving_side, details]
options B: [directed, driving_side, details, equicost]
RETURNS SET OF (seq, [start_vid], node, edge, cost, agg_cost)
OR EMPTY SET
```
While the pgr_withPointsDD function has been successfully implemented, further improvements are necessary. Specifically, the result columns need to include depth of node, and the 'driver_side' optional parameter requires refinement to enhance routing control and accuracy. Additionally, normalizing the output of all overloads will make the function more user-friendly.<br>
The pgr_withPointDD function will likely officially be part of the next major release, so it is very important to overload and improve it.

## Benefits to the Community
- The pgr_withPointsDD function is, in fact, the pgr_drivingDistance function equipped to handle routing issues where the inputs are custom points rather than existing nodes in the graph. This makes it better suited for use in real-world scenarios, providing more practical routing solutions.
- Standardize the output of the function pgr_withPointsDD by adding a column to make the returns including the depth of node, so that it has a unified output with other DD functions and expand the usability of the function.
- Improve documentation on how to migrate to new features, making it easy for users and other developers to adapt to the new overloaded function.

## Deliverables
- pgr_withPointsDD with all overloads:
  - single vertex
  - multiple vertices
- driving_side CHAR:
  - Before:<br>
Value in `[r, l, b]` indicating if the driving side is:<br>
`r` for right driving side.<br>
`l` for left driving side.<br>
`b` for both.<br>
  - After:
Value in `[r, R, L, l]` indicating if the driving side is:<br>
`r,R` for right driving side.br>
`l,L` for left driving side.<br>
Any other value (including NULL) will be considered as `r`.<br>
- Return columns on all overloads:
  - Before: `seq, [start_vid], node, edge, cost, agg_cost`
  - After: `seq, depth, start_vid, node, edge, cost, agg_cost`

- Users Documentation of the function.
- Documentation on how to migrate to the new function.
- pgTap test cases.

## Detailed Proposal
[Detailed Proposal in PDF format](https://drive.google.com/file/d/1YNvnUG54de0QmCJZY_i_Ou_0mV5IC4J2/view?usp=share_link)


## Participants
|Title|GitHub Handle|Name|
|----|----|----|
|1st Mentor|[@robe2](https://github.com/robe2)|Regina Obe|
|2nd Mentor|[@cvvergara](https://github.com/cvvergara)|Vicky Vergara|
|Student Developer|[@squarege](https://github.com/squarege)|Yige Huang|

# Weekly Report And Plan
## Community Bonding Period (May 4 - May 28)
- Introduce myself to the community, interact with mentors,  and actively get involved in the discussion.
- Setting up the Development Environment
- Develop a better understanding of PostgreSQL, PostGIS and how they interact with pgRouting.
- Set up the wiki page to keep track of weekly progress.
### Report//todo
- **Introductory Mail** - [[SoC]](https://lists.osgeo.org/pipermail/soc/2023-May/005005.html), [[pgrouting-dev]](https://lists.osgeo.org/pipermail/pgrouting-dev/2023-May/002433.html)
- **Commmunity Bonding Period Report Mail** - [[SoC]](), [[pgrouting-dev]]()

### Tasks
- [x] Create the OSGeo User ID，request writing access to the OSGeo wiki, for editing all info related to my project.
- [x] Set up the development environment.
- [x] Interact with mentors, introduce myself to the community, and actively get involved in the discussion.
- [x] Set up a wiki page to keep track of weekly progress.
- [x] Add a wiki link to OSGeo's accepted student's wiki page.
- [x] Studied GSoC students guide and the OSGeo recommendations for students.
- [x] Introduce myself and my project on OSGeo's SOC and pgrouting-dev mailing list.
- [x] Get familiar with pgRouting’s development style. Understand expected coding, documentation, and testing standards set by pgRouting.
- [x] Develop a better understanding of PostgreSQL, PostGIS, Pl/pgSQL, and how they interact with pgRouting.
- [x] Learn to create unit tests using pgTAP.
- [x] Learned how and where to create Pull Request, merge and how to commit, etc.
- [x] Created a public repository [`GSoC-pgRouting`](https://github.com/squarege/GSoC-pgRouting) where all my works are reflected in the GSoC period.
- [x] Created a new branch named [`yige-2023`](https://github.com/pgRouting/GSoC-pgRouting/tree/yige-2023) in the GSoC-pgRouting repository, where I will be merging all the Pull Requests.

### Meetings
1. **May 8th**
     - Clarified the content structure of osgeo wiki page and pgrouting GSoC wiki page
     - Reviewed pgRouting GSoC wiki page
     - Dealt with an issue [New OSGeo users are unable to edit the wiki pages](https://trac.osgeo.org/osgeo/ticket/2927)
2. **May 15th**
     - Discussed whether should change or [keep the function names](https://github.com/pgRouting/GSoC-pgRouting/issues/287).
3. **May 29th**
     - Prepared branch on GSoC repository
     - Made first PR to the prepared branch
     - Got clarity on where to begin work.


## First Coding Period (May 29 - July 10)
### Week 1 (May 29 - Jun 4)
- Basic skeleton for documentation
and tests
- Code skeleton of SQL , C and C++ code
### Week 1 report

- **Report Mail** - [[SoC]](https://lists.osgeo.org/pipermail/soc/2023-June/005028.html), [[pgrouting-dev]](https://lists.osgeo.org/pipermail/pgrouting-dev/2023-June/002442.html)

- **What did I get done this week?**

  * Created a branch in the GSoC-pgRouting repository.
  * Follow mentor's [guide](https://github.com/pgRouting/GSoC-pgRouting/issues/289): Watched video at: [pr-2521-simplify-dijkstra-code](https://video.osgeo.org/w/qC7HNRU783f6aqpysigF87), together with the PR: [pgRouting/pgrouting#2521](https://github.com/pgRouting/pgrouting/pull/2521).
  * Studied how to standardize the output columns of a function, adjust documentation queries results, and other related tasks by following PR: [pgRouting/pgrouting#2516](https://github.com/pgRouting/pgrouting/pull/2516).
  * Made a [PR](https://github.com/pgRouting/GSoC-pgRouting/pull/291) of adding my name to the contributor's list.

- **What do I plan on doing next week?**

  * Catch up on my week 1 work.
  * Start standardizing the output columns of `pgr_withPointsDD`.

- **Am I blocked on anything?**

Due to my final exams, I wasn't able to devote so much time to the project that there was no real progress in code. But I will catch up on my work in the coming week.
I have already communicated about this and received approval from mentor.

### Week 2 (Jun 5 - Jun 11)
- Design and modify the acceptable values of the 'driving_side' parameter.

### Week 2 report

- **Report Mail** - [[SoC]](https://lists.osgeo.org/pipermail/soc/2023-June/005036.html), [[pgrouting-dev]](https://lists.osgeo.org/pipermail/pgrouting-dev/2023-June/002447.html)

- **What did I get done this week?**

  * Standardized the output columns of `pgr_withPointsDD` by adding a column `start_vid` in single vertex overload.
  * Changed acceptable values of the optional parameter `driving_side`:
       * from:
        Value in `[r, l, b]` indicating if the driving side is:<br>
        `r` for right driving side.<br>
        `l` for left driving side.<br>
        `b` for both.<br>
       * to:
        Value in `[r, R, L, l]` indicating if the driving side is:<br>
        `r,R` for right driving side.<br>
        `l,L` for left driving side.<br>
        Any other value (including NULL) will be considered as `r`.<br>
  * Updated pgTap.

- **What do I plan on doing next week?**

  * Work on adding a new column `depth` to pgr_withPointsDD.
  * Reference pgr_primDD/pgr_kruskalDD to carry out the work.

- **Am I blocked on anything?**
  * No.

### Week 3 (Jun 12 - Jun 18)
- Design and implement the addition of a 'depth' column to the result columns.

### Week 3 report

- **Report Mail** - [[SoC]](https://lists.osgeo.org/pipermail/soc/2023-June/005046.html), [[pgrouting-dev]](https://lists.osgeo.org/pipermail/pgrouting-dev/2023-June/002452.html)

- **What did I get done this week?**

  * Had a meeting with mentors and identified a new function signature, which can be found [here](https://github.com/pgRouting/GSoC-pgRouting/issues/300).
  * Reverted last week's changes
  * Created new `pgr_withPointsDD`: 
```
pgr_withPointsDD([Edges SQL, Points SQL, root vid, distance, driving side, [options A])
pgr_withPointsDD([Edges SQL, Points SQL, root vid, distance, driving side, [options B])
options A: [directed,  details]
options B: [directed,  details, equicost]

RETURNS SET OF (seq, start_vid, node, edge, cost, agg_cost)
OR EMPTY SET

where: In driving side, "Both" is only valid on undirected graphs
```

- **What do I plan on doing next week?**

  * adding `depth` output column to new pgr_withPointsDD.

- **Am I blocked on anything?**

NO.

### Week 4 (Jun 19 - Jun 25)
- Implementing pgr_withPointsDD() function with all overloads (Single Vertex & Multiple Vertices).

### Week 4 report

- **Report Mail** - [[SoC]](https://lists.osgeo.org/pipermail/soc/2023-June/005056.html), [[pgrouting-dev]](https://lists.osgeo.org/pipermail/pgrouting-dev/2023-June/002459.html)

- **What did I get done this week?**

  * Work on the feedback last week.
  * Create basic skeleton for calculating `depth`, more details can be found [here](https://github.com/pgRouting/GSoC-pgRouting/pull/309).

- **What do I plan on doing next week?**

  * Continue the work of adding `depth` output column.

- **Am I blocked on anything?**

  * Due to the lack of understanding of pgRouting's graph, edge, node and other related data structures and vistor, my coding work is somewhat difficult. But I will learn about them by reading the source code and constantly debugging experiments. Hope to finish the work of adding the new column next week without a hitch.

### Week 5 (Jun 26 - Jul 2)
- Prepare the test data and design SQL query.
### Week 5 report

- **Report Mail** - [[SoC]](https://lists.osgeo.org/pipermail/soc/2023-July/005061.html), [[pgrouting-dev]](https://lists.osgeo.org/pipermail/pgrouting-dev/2023-July/002461.html)

- **What did I get done this week?**

  * Finished the work of adding new output column `depth`.
  * Tested locally and got expected results.

- **What do I plan on doing next week?**

  * Catch up previous plans.
  * Design more SQL query test.

- **Am I blocked on anything?**
  * NO.

### Week 6 (Jul 3 - Jul 9)
- Basic testing of the function.
- Prepare First coding report.

### Week 6 report

- **Report Mail** - [[SoC]](https://lists.osgeo.org/pipermail/soc/2023-July/005075.html), [[pgrouting-dev]](https://lists.osgeo.org/pipermail/pgrouting-dev/2023-July/002470.html)

- **What did I get done this week?**

  * Checked `driving side` parameter at SQL level instead of C/C++ level.
  * Updated docqueries for the old withPointsDD function.
  * Fixed bug.

- **What do I plan on doing next week?**

  * Prepare for First Evaluation.
  * Discuss progress and something difficulties with mentor.
  * Work on feedback.

- **Am I blocked on anything?**
  * Lack of knowledge about pgtap, it takes time to learn. I will ask mentor for guidance when necessary.

## First Evaluation Period(July 10 - July 14)
- Submit working pgr_withPointsDD() function along (without pgTap test and documentation).

## Second Coding Period(July 14 - Aug 21)
### Week 7 (Jul 14 - Jul 16)
- Work on the feedback as provided from the First Evaluation.
- Bug fixing.
- Prepare second coding period Synopsis.

### Week 7 report

- **Report Mail** - [[SoC]](https://lists.osgeo.org/pipermail/soc/2023-July/005076.html), [[pgrouting-dev]](https://lists.osgeo.org/pipermail/pgrouting-dev/2023-July/002471.html)

- **What did I get done this week?**

  * [Discussed](https://github.com/pgRouting/GSoC-pgRouting/issues/300#issuecomment-1637064592) the meaning of `driving side` with mentors and other GSoC students.
  * Updated documentation.
  * Fixed pgtap tests. The pgtap tests of pgr_withPointsDD now pass in both new & old versions.
  * Fixed a bug like [issues979](https://github.com/pgRouting/pgrouting/issues/979) for the new pgr_withPointsDD function.

- **What do I plan on doing next week?**

  * Validate 'driving side' parameter.
  * Work on feedback.

- **Am I blocked on anything?**
  * No this week.

### Week 8 (Jul 17 - Jul 23)
- pgTap unit tests.

### Week 8 report

- **Report Mail** - [[SoC]](https://lists.osgeo.org/pipermail/soc/2023-July/005084.html), [[pgrouting-dev]](https://lists.osgeo.org/pipermail/pgrouting-dev/2023-July/002476.html)

- **What did I get done this week?**

  * Removed the extraneous files and combined them with the old files.
  * Validated `driving side` as mentioned in [here](https://github.com/pgRouting/GSoC-pgRouting/issues/300#issuecomment-1638419933):
    * if directed graph then valid values `r` & `l`.
    * if undirected graph then valid values `b`.
  * Adjusted pgtap tests and docqueries.
  * Made my code pass all the tests.

- **What do I plan on doing next week?**

  * Update documentation.

- **Am I blocked on anything?**
  * No.

### Week 9 (Jul 24 - Jul 30)
- Migration documentation
- Query test using sample data on pgRouting documentation.

### Week 9 report

- **Report Mail** - [[SoC]](https://lists.osgeo.org/pipermail/soc/2023-July/005092.html), [[pgrouting-dev]](https://lists.osgeo.org/pipermail/pgrouting-dev/2023-July/002480.html)

- **What did I get done this week?**

  * Mentor's guidance [issue](https://github.com/pgRouting/GSoC-pgRouting/issues/328)
  * Documentation of pgr_withPointsDD.
  * Migration guide.

  * [Link](https://github.com/pgRouting/GSoC-pgRouting/actions/runs/5647378653) of update test CI (before handling the update tests). 

- **What do I plan on doing next week?**

  * Meeting with mentors.
  * Working on update tests.

- **Am I blocked on anything?**
  * No.

### Week 10 (Jul 31 - Aug 6)
- Fixing bugs, testing more.
- Working on the details of the document.

### Week 10 report

- **Report Mail** - [[SoC]](https://lists.osgeo.org/pipermail/soc/2023-August/005098.html), [[pgrouting-dev]](https://lists.osgeo.org/pipermail/pgrouting-dev/2023-August/thread.html)

- **What did I get done this week?**

  * Practiced:
    * Do cherry-pick to get the latest commit on the develop branch.
    * Try to create a new [tag](https://github.com/squarege/GSoC-pgRouting/releases/tag/pgr_withPointsDD-Aug-1).
    * Do rebase, resolve all conflicting codes and save the result as a [tag](https://github.com/squarege/GSoC-pgRouting/releases/tag/yige-practice-rebase).
  * Improved documentation of pgr_withPointsDD.
  * Watched Twitch by Vicky to learn how to prepare for a PR.
  * Removed code that should have been removed before.

- **What do I plan on doing next week?**

  * Meeting with mentors.
  * Start preparing for PR to the main repo.

- **Am I blocked on anything?**
  * No.

### Week 11 (Aug 7 - Aug 13)
- Preparing for Final Delivery.
- Integrating to develop branch in the main repository.

### Week 11 report

- **Report Mail** - [[SoC]](https://lists.osgeo.org/pipermail/soc/2023-August/005106.html), [[pgrouting-dev]](https://lists.osgeo.org/pipermail/pgrouting-dev/2023-August/002494.html)

- **What did I get done this week?**

  * Handled old and new code with just one function (aka simplify the code) in:
    * include/drivers/driving_distance/withPoints_dd_driver.h
    * src/driving_distance/many_to_dist_withPointsDD.c
    * src/driving_distance/withPoints_dd_driver.cpp
  * Removed duplicate code.

- **What do I plan on doing next week?**

  * Meeting with mentors.
  * Verify documentation and migration documentation works.
  * Prepare final submission.

- **Am I blocked on anything?**
  * No.

### Week 12 (Aug 14 - Aug 20)
- Review, complete and finalize all documentation and tests.
- Create a detailed final report.

### Week 12 report

- **Report Mail** - [[SoC]](https://lists.osgeo.org/pipermail/soc/2023-August/005118.html), [[pgrouting-dev]](https://lists.osgeo.org/pipermail/pgrouting-dev/2023-August/002500.html)

- **What did I get done this week?**

  * Modifying code with vicky's suggestion.
  * Fixing update test.
  * Updating v3.6 release note and NEWS.
  * Rebase my code with nice commit log and merged into [develop-try1](https://github.com/pgRouting/GSoC-pgRouting/pull/346) branch

- **What do I plan on doing contributor evaluation period?**

  * Submit final report on wiki and GSoC Dashboard

- **Am I blocked on anything?**
  * No.

## Final Evaluation Period(Aug 21 - 28)
- Submit complete project with all required functions, documentation and unit pgTap test cases.
- Submit final report and evaluation of mentors.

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

# Slides
https://drive.google.com/file/d/1rQUkA5XaKqpIv5iG0OfYPsLTb7MHsh4_/view?usp=sharing

# Final Report
**Report Mail** - [[SoC]](https://lists.osgeo.org/pipermail/soc/2023-August/005119.html)

Hello everyone,

As GSoC comes to a close, I am pleased to present my final report
summarizing the work I have accomplished over the past twelve weeks. This
period has been an incredible experience, providing me with valuable
learning opportunities while collaborating with the pgRouting community and
mentors. The report adheres to the guidelines outlined by [Google](https://developers.google.com/open-source/gsoc/help/work-product) and
[OSGeo GSoC Admins](https://lists.osgeo.org/pipermail/soc/2023-August/005114.html).

1. (a) **Title**: Improving Parameters and Standardizing Results in
pgr_withPointsDD Function for pgRouting <br>
   (b) **Organization**: pgRouting under OSGeo

2. **Abstract**:
This project aims to enhance the functionality of the pgr_withPointsDD
function in pgRouting by improving the 'driver_side' optional parameter,
adding a result column and normalizing the output. And all overloads will
be implemented (Single vertex & Multiple vertices).

The pgr_withPointsDD function modifies the graph to include points and
using Dijkstra algorithm, extracts all the nodes and points that have costs
less than or equal to the value from the starting point. The edges
extracted will conform to the corresponding spanning tree.

During the project, after discussions, the expectations for this function
were somewhat different from the original proposal. The final outcome is as
follows:

   - The function signatures have changed, incorporating new columns in the
   new signatures.
   - The function primarily caters to driving cases, hence the
   'driver_side' parameter has transitioned from optional to mandatory.
   Moreover, the valid values for this parameter differ for directed and
   undirected graphs.


3. **The state of the art before GSoC:**

Signature of current pgr_withPointsDD function:

   - The `driving_side` parameter is optional.
   - Default value of `driving_side` is `b`.

Results of current pgr_withPointsDD function:

   - Depending on the overload used, the columns `start_vid` might be
   missing.
   - Overload pgr_withPointsDD (Single vertex) does not have `start_vid`.

While the pgr_withPointsDD function has been successfully implemented,
further improvements are necessary. Specifically, the result columns need
to include depth of node, and the 'driver_side' optional parameter requires
refinement to enhance routing control and accuracy. Additionally,
normalizing the output of all overloads will make the function more
user-friendly. The pgr_withPointDD function will likely officially be part
of the next major release, so it is very important to overload and improve
it.

4. **The addition (added value) that your project brought to the software:**

The deliverables include code, documentation, documentation tests, and the
pgTAP tests of pgr_withPointsDD function:

In all the overloads, the function signatures have been modified:

   - The `driving_side` parameter now is compulsory.
   - Valid values differ for directed and undirected graphs.
      - Does not have a default value.
      - In directed graph, valid values are [r, R, l, L]
      - In undirected graph, valid values are [b, B]

Standardize the output by adding a column to make the returns including the
depth of node, so that it has a unified output with other DD functions and
expand the usability of the function. Return columns on all overloads:

   - Before: seq, [start_vid], node, edge, cost, agg_cost
   - After: seq, depth, start_vid, node, edge, cost, agg_cost

Improve documentation on how to migrate to new features, making it easy for
users and other developers to adapt to the new overloaded function.

5. **Potential Future Work:**

The work on the pgr_withPointsDD function has already been completed.
However, in line with the goal of standardizing similar functions, the
signatures of other relevant functions can also be improved.

Specifically, it would be beneficial to add an optional parameter
'equicost' to the pgr_kruskalDD and pgr_primDD functions, similar to other
DD functions. This addition would enhance the functionality and consistency
across these functions.

6. **Links**:

   - **Tag:**
      - pgr_withPointsDD (2023-squarege-withPointsDD-overloads):
      https://github.com/pgRouting/GSoC-pgRouting/releases/tag/2023-squarege-withPointsDD-overloads

   - **Pull Request**
      - Final Pull Request: Modifying withpointsdd:
      https://github.com/pgRouting/pgrouting/pull/2544
      - Subsequent Pull Request: Modifying withpointsdd supplement:
      https://github.com/pgRouting/pgrouting/pull/2545
      - Intermediate weekly Pull Requests created in GSoC-pgRouting
      repository:
      https://github.com/pgRouting/GSoC-pgRouting/pulls?q=is%3Apr+author%3Asquarege+created%3A%3C2023-08-28+

   - **Wiki Page:**
      - https://github.com/pgRouting/pgrouting/wiki/GSoC-2023-Improving-Parameters-and-Standardizing-Results-in-pgr_withPointsDD-Function-for-pgRouting


7. **Image**:

   - Example image:
   https://drive.google.com/file/d/1rQUkA5XaKqpIv5iG0OfYPsLTb7MHsh4_/view?usp=sharing

I am thrilled to be a part of the incredible GSoC and OSGeo communities.
This experience has been tremendously valuable. It would bring me immense
joy to see my code benefit the community. Lastly, thank you everyone for
the supports!

Thanks and Regards,

Yige Huang



# Pre-Bonding Period (Mar 22 - Apr 4)
- [Task 1: Intent of application](https://github.com/pgRouting/GSoC-pgRouting/issues/277#issuecomment-1479074842)
- [Task 2: Experience with GitHub & Git](https://github.com/squarege/GSoC-pgRouting/issues/1)
  - [PR-Link](https://github.com/pgRouting/GSoC-pgRouting/pull/278#)
- [Task 3: Build locally pgRouting](https://github.com/squarege/GSoC-pgRouting/issues/2)
- [Task 4: Get familiar with C++](https://github.com/squarege/GSoC-pgRouting/issues/3)
- [Task 5: Get familiar with pgRouting](https://github.com/squarege/GSoC-pgRouting/issues/4)
# References
- [pgr_primDD — pgRouting Manual (3.6-dev)](https://docs.pgrouting.org/dev/en/pgr_primDD.html)
- [pgr_kruskalDD — pgRouting Manual (3.6-dev)](https://docs.pgrouting.org/dev/en/pgr_kruskalDD.html)
- [pgr_drivingDistance — pgRouting Manual (3.6-dev)](https://docs.pgrouting.org/dev/en/pgr_drivingDistance.html)
- [pgr_withPointsDD - Proposed — pgRouting Manual (3.6-dev)](https://docs.pgrouting.org/dev/en/pgr_withPointsDD.html#edges-sql)
- [Sample Data — pgRouting Manual (3.6-dev)](https://docs.pgrouting.org/dev/en/sampledata.html#sample-data)