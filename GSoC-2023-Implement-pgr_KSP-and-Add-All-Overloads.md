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
    - [Week 1 Report](#week-1-report)
    - [Week 2 Report](#week-2-report)
    - [Week 3 Report](#week-3-report)
    - [Week 4 Report](#week-4-report)
    - [Week 5 Report](#week-5-report)
    - [Week 6 Report](#week-6-report)
  - [First Evaluation Period(July 10 - July 14)](#first-evaluation-periodjuly-10---july-14)
  - [Second Coding Period(July 14 - Aug 27)](#second-coding-periodjuly-14---aug-27)
    - [Week 7 Report](#week-7-report)
    - [Week 8 Report](#week-8-report)
    - [Week 9 Report](#week-9-report)
    - [Week 10 Report](#week-10-report)
    - [Week 11 Report](#week-11-report)
    - [Week 12 Report](#week-12-report)
  - [Final Evaluation Period(Aug 28 - Sep 4)](#final-evaluation-periodaug-28---sep-4)
- [Log of Pull Requests](#log-of-pull-requests)
- [Final Report](#final-report)
- [References](#references)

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

### Week 2 Report
   - **Report Mail** - [SoC](https://lists.osgeo.org/pipermail/soc/2023-June/005035.html), [pgRouting-dev](https://lists.osgeo.org/pipermail/pgrouting-dev/2023-June/002446.html)
   - **The work I did in this week:**
       * Watch Twitch about the simplification of bdAstar
       * Added all the overloads in pgr_ksp and passed doc-queries
       * PR Link: [Link](https://github.com/pgRouting/GSoC-pgRouting/pull/295)
   - **My Plans for next week:**
      * Catch up on my week 2 work.
      * fix pgtap cases.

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

### Week 4 Report
   - **Report Mail** - [SoC](https://lists.osgeo.org/pipermail/soc/2023-June/005052.html), [pgRouting-dev](https://lists.osgeo.org/pipermail/pgrouting-dev/2023-June/002456.html)
   - **The work I did in this week:**
       * Did changes suggested by @krashish8 in the previous pull request [Link](https://github.com/pgRouting/GSoC-pgRouting/pull/302)
       * Study migration guide [Link]( https://docs.pgrouting.org/latest/en/migration.html)
       * PR Link: [Link](https://github.com/pgRouting/GSoC-pgRouting/pull/307)
   - **My Plans for next week:**
      * Catch up on my week 4 work.
      * Fix pgtap cases.

### Week 5 Report
   - **Report Mail** - [SoC](https://lists.osgeo.org/pipermail/soc/2023-July/005063.html), [pgRouting-dev](https://lists.osgeo.org/pipermail/pgrouting-dev/2023-July/002462.html)
   - **The work I did in this week:**
       * added start_vid and end_vid to the one-to-one overload
       * fixed pgtap tests (type_checks.pg)
       * PR Link: [Link](https://github.com/pgRouting/GSoC-pgRouting/pull/312)
   - **My Plans for next week:**
      * Catch up on my week 5 work.
      * Will start working on documentation.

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
-  Submit a working pgr_ksp( ) function with its documentation (without pgTap tests).

## Second Coding Period(July 14 - Aug 27)

### Week 7 Report
   - **Report Mail** - [SoC](https://lists.osgeo.org/pipermail/soc/2023-July/005081.html), [pgRouting-dev](https://lists.osgeo.org/pipermail/pgrouting-dev/2023-July/002474.html)
   - **The work I did in this week:**
       * Fixed the pgtap test cases.
       * Fixed the documentation.
       * Removed the extraneous v4 files and combined them with the old files.
       * PR Link: [Link](https://github.com/pgRouting/GSoC-pgRouting/pull/322)
   - **My Plans for next week:**
      * Catch up on my week 7 work.

### Week 8 Report
   - **Report Mail** - [SoC](https://lists.osgeo.org/pipermail/soc/2023-July/005083.html), [pgRouting-dev](https://lists.osgeo.org/pipermail/pgrouting-dev/2023-July/002475.html)
   - **The work I did in this week:**
       * updated following pagtap tests files:
       * no_crash_test.
       * inner_query.
       * PR Link: [Link](https://github.com/pgRouting/GSoC-pgRouting/pull/326)
   - **My Plans for next week:**
      * Catch up on my week 8 work.

### Week 9 Report
   - **Report Mail** - [SoC](https://lists.osgeo.org/pipermail/soc/2023-July/005091.html), [pgRouting-dev](https://lists.osgeo.org/pipermail/pgrouting-dev/2023-July/002479.html)
   - **The work I did in this week:**
       * updated [doc][migration]
       * PR Link: [Link](https://github.com/pgRouting/GSoC-pgRouting/pull/330)
   - **My Plans for next week:**
      * Catch up on my week 9 work.

### Week 10 Report
   - **Report Mail** - [SoC](https://lists.osgeo.org/pipermail/soc/2023-August/005099.html), [pgRouting-dev](https://lists.osgeo.org/pipermail/pgrouting-dev/2023-August/002484.html)
   - **The work I did in this week:**
       * updated inner_query.pg
       * updated no_crash.pg
       * updated types_check.pg
       * dropped pgr_ksp in build-extension-update-file
       * Create a tag [link](https://github.com/pgRouting/GSoC-pgRouting/releases/tag/2023-Aniket-debug-pgr_ksp)
       * Update tests before week 10 starts: [link](https://github.com/pgRouting/GSoC-pgRouting/actions/runs/5647407598)
       * Update tests at the end of week 10: [link](https://github.com/pgRouting/GSoC-pgRouting/actions/runs/5780950837) 
       * PR Link: [Link](https://github.com/pgRouting/GSoC-pgRouting/pull/336)
   - **My Plans for next week:**
      * Catch up on my week 10 work.

### Week 11 Report
   - **Report Mail** - [SoC](https://lists.osgeo.org/pipermail/soc/2023-August/005105.html), [pgRouting-dev](https://lists.osgeo.org/pipermail/pgrouting-dev/2023-August/002493.html)
   - **The work I did in this week:**
       * Get reviewed my work by @cvvergara.
       * [doc] changes suggested by @cvvergara.
       * [ksp] changes suggested by @cvvergara.
       * PR Link: [Link](https://github.com/pgRouting/GSoC-pgRouting/pull/343)
   - **My Plans for next week:**
      * Work on rebasing.

### Week 12 Report
   - **Report Mail** - [SoC](https://lists.osgeo.org/pipermail/soc/2023-August/005117.html), [pgRouting-dev](https://lists.osgeo.org/pipermail/pgrouting-dev/2023-August/002499.html)
   - **The work I did in this week:**
      * Practice rebasing
      * Created the tag
      * Practice Final [Pull Request](https://github.com/pgRouting/GSoC-pgRouting/pull/354) to develop-try1 branch
      * Created final Pull Request
      * PR Link: [Link](https://github.com/pgRouting/pgrouting/pull/2547)

## Final Evaluation Period(Aug 28 - Sep 4)
-  Mentors will evaluate my work.
-  Mentors will submit my final evaluations.

# Log of Pull Requests

| Pull Request | Description | Date | Status |
| ------------ | ----------- | ---- | ------ |
| [#2547](https://github.com/pgRouting/pgRouting/pull/2537) |  GSoC-2023: Modifying KSP | August 23rd, 2023 | merged |
| [#354](https://github.com/pgRouting/GSoC-pgRouting/pull/354) |  GSoC-2023: Aniket Agarwal Week 12 | August 17th, 2023 | Closed |
| [#343](https://github.com/pgRouting/GSoC-pgRouting/pull/343) |  GSoC-2023: Aniket Agarwal Week 11 | August 13th, 2023 | merged |
| [#336](https://github.com/pgRouting/GSoC-pgRouting/pull/336) |  GSoC-2023: Aniket Agarwal Week 10 | August 6th, 2023 | merged |
| [#330](https://github.com/pgRouting/GSoC-pgRouting/pull/330) |  GSoC-2023: Aniket Agarwal Week 9 | July 30th, 2023 | merged |
| [#326](https://github.com/pgRouting/GSoC-pgRouting/pull/326) |  GSoC-2023: Aniket Agarwal Week 8 | July 23rd, 2023 | merged |
| [#322](https://github.com/pgRouting/GSoC-pgRouting/pull/322) |  GSoC-2023: Aniket Agarwal Week 7 | July 16th, 2023 | merged |
| [#316](https://github.com/pgRouting/GSoC-pgRouting/pull/316) |  GSoC-2023: Aniket Agarwal Week 6 | July 9th, 2023 | merged |
| [#312](https://github.com/pgRouting/GSoC-pgRouting/pull/312) |  GSoC-2023: Aniket Agarwal Week 5 | July 2nd, 2023 | merged |
| [#307](https://github.com/pgRouting/GSoC-pgRouting/pull/307) |  GSoC-2023: Aniket Agarwal Week 4 | June 25th, 2023 | merged |
| [#302](https://github.com/pgRouting/GSoC-pgRouting/pull/302) |  GSoC-2023: Aniket Agarwal Week 3 | June 18th, 2023 | merged |
| [#295](https://github.com/pgRouting/GSoC-pgRouting/pull/295) |  GSoC-2023: Aniket Agarwal Week 2 | June 10th, 2023 | merged |
| [#290](https://github.com/pgRouting/GSoC-pgRouting/pull/290) |  GSoC-2023: Aniket Agarwal Week 1 | June 6th, 2023 | merged |

# Final Report

**Report Mail** - [[SoC]](https://lists.osgeo.org/pipermail/soc/2023-August/005117.html), [[pgrouting-dev]](https://lists.osgeo.org/pipermail/pgrouting-dev/2023-August/002499.html) (sent to these two mailing lists of OSGeo).

Hello everyone,

With GSoC coming to an end, I hereby present my final report of the work I have done over the past three months. It has been an amazing experience and great learning, working with the pgRouting community and mentors. This report follows the guidelines set by [Google](https://developers.google.com/open-source/gsoc/help/work-product) and [OSGeo GSoC Admins](https://lists.osgeo.org/pipermail/soc/2023-August/005114.html).

**Title:** 

  - Implement pgr_KSP and Add All Overloads

**Organisation:** 

  - pgRouting under OSGeo

**Abstract:**

  - This GSoC project deals with the implementation of the Overloads of the existing function pgr_KSP in pgRouting.
  - **pgr_KSP** This function is used to Calculate the K Shortest Paths between the source and target node of a graph.
  - The addition of Overloads will help to calculate the K Shortest Paths for the following scenarios.
      - *single source and multiple targets*
      - *multiple sources and single target*
      - *multiple sources and multiple targets*
      - *combinations of sources and targets*

**The State of the Project Before GSoC:** 

  - The pgr_KSP function was already there in pgRouting but it didn’t have the following overloads One-to-Many, Many-to-One, Many-to-Many, and Combinations.

**The addition that my project brought to pgRouting:** 

  - The pgr_ksp function has expanded its functionality and usability by incorporating various overload options. These options include:

  - One-to-Many Paths: Users can now find the k shortest paths from a single source to multiple target nodes. This is useful in scenarios where you have one starting location (source) and multiple potential destinations (targets).

  - Many-to-One Paths: Similarly, users can find the k shortest paths from multiple source nodes to a single target node. This could be used when you have several starting locations and want to reach a common destination.

  - Many-to-Many Paths: Your implementation allows users to find the k shortest paths between multiple source nodes and multiple target nodes. This covers more complex scenarios where there are multiple starting and ending locations.

  - Combinations of Sources and Targets: Your work enables users to mix and match different source and target combinations, creating a flexible solution that caters to a wide range of routing requirements.

  - By adding these overloads, the pgr_ksp function is more versatile and capable of addressing various routing needs. This expansion of functionality enhances the usefulness of pgRouting for real-world applications, making it more accessible and valuable to developers, researchers, and users who require advanced routing solutions.

**Potential Future Work:**

  - *Performance Optimization:* As the complexity of routing scenarios increases, the computation time for finding k shortest paths can also grow. There's potential to further optimize the algorithm, perhaps by exploring parallel processing, heuristics, or indexing techniques to speed up the computation of paths.
  - *Documentation and Examples:* Comprehensive documentation and usage examples are crucial for users to understand and utilize the function effectively. Improving documentation and providing practical examples would aid in the adoption of your enhancements.

**Links:**

- **Tags:**
    - pgr_KSP (2023-aniket-KSP-overloads): https://github.com/pgRouting/GSoC-pgRouting/releases/tag/2023-aniket-KSP-overloads

- **Pull Requests:**
  - **Final Pull Request:** [(#2547)](https://github.com/pgRouting/pgrouting/pull/2547).

  - **Intermediate pull requests:** https://github.com/pgRouting/GSoC-pgRouting/pulls?q=is%3Apr+author%3AAniket-debug

- **Project Documentation (Wiki Page):** https://github.com/pgRouting/pgrouting/wiki/GSoC-2023-Implement-pgr_KSP-and-Add-All-Overloads

**Images:**

   - Example Image: [Link](https://drive.google.com/file/d/1BHN0w7t3_HCM6t_x0c_3IKVpj1GH_BBG/view?usp=sharing)

I am absolutely thrilled to have had the incredible opportunity to be a part of both the GSoC and OSGeo communities. The knowledge and skills I've gained throughout this enriching period are invaluable assets that will undoubtedly shape my path in future development endeavours. Knowing that my code could potentially bring value to the community fills me with great satisfaction. I want to express my heartfelt gratitude to everyone who has offered their unwavering support and guidance. Here's to the power of collaboration and shared learning! Thank you all immensely!

Thanks and Regards,

Aniket Agarwal

# References
- [pgRouting GSoC Ideas](https://github.com/pgRouting/pgrouting/wiki/GSoC-Ideas%3A-2023)
- [pgRouting Documentation](https://docs.pgrouting.org/latest/en/index.html)
- [Algorithms Index for pgRouting](https://docs.pgrouting.org/dev/en/genindex.html)
- [pgRouting Sample Graph Data for pgTap testing](https://docs.pgrouting.org/latest/en/sampledata.html)
- [pgr_ksp() Documentation](https://docs.pgrouting.org/latest/en/pgr_KSP.html)
- [Wikipedia](https://en.wikipedia.org/wiki/Yen%27s_algorithm) Yen’s Algorithm
- [Boost](https://www.boost.org/doc/libs/1_78_0/libs/graph/doc/table_of_contents.html)  Library
- [pgr_dijkstra()](https://docs.pgrouting.org/latest/en/pgr_dijkstra.html#pgr-dijkstra) Documentation
- [OSGeo GSoC](https://wiki.osgeo.org/wiki/Google_Summer_of_Code_Recommendations_for_Students) recommendation
- [GSoC](https://summerofcode.withgoogle.com/rules) Program rules



