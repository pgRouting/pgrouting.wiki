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
         * [Week -1 (May 13 - May 19)](#week--1)
         * [Week 0 (May 20 - May 26)](#week-0)
      * [First Coding Period](#first-coding-period)
         * [Week 1 (May 27 - June 2) (Plan: 15 hours)](#week-1)
         * [Week 2 (June 3- June 9) (Plan: 15 hours)](#week-2)
         * [Week 3 (June 10 - June 16) (Plan: 15 hours)](#week-3)
         * [Week 4 (June 17 - June 23) (Plan: 15 hours)](#week-4)
         * [Week 5 (June 24 - June 30) (Plan: 15 hours)](#week-5)
         * [Week 6 (July 1 - July 7) (Plan: 15 hours)](#week-6)
      * [Second Coding Period](#second-coding-period)
         * [Week 7 (July 15th - July 21st) (Plan: 15 hours)](#week-7)
         * [Week 8 (July 22 - July 28) (Plan: 15 hours)](#week-8)
         * [Week 9 (July 29 - August 04) (Plan: 15 hours)](#week-9)
         * [Week 10 (August 05 - August 11) (Plan: 15 hours)](#week-10)
         * [Week 11 (August 12 - August 18) (Plan: 15 hours)](#week-11)
         * [Week 12 (August 19 - August 25) (Plan: 15 hours)](#week-12)
   * [Log of Pull Requests](#log-of-pull-requests)
   * [Final Report](#final-report)
   * [References](#references)

# Proposal

## Brief Description

The project aims to add the following algorithm to in pgRouting during GSoC 2024:

* **Brandes Betweenness Centrality**

  * Betweenness centrality is a measure of node importance based on the number of shortest paths between other node pairs that pass through that node.
  * Brandes's algorithm exploits the sparse nature of typical real-world graphs, and computes the betweenness centrality score for all vertices in the graph
  * It is implemented in the Boost Graph Library as **Boost::brandes_betweenness_centrality**
  * It works **O(VE)** for unweighted graphs and **O(VE + V(V+E) log V)** for weighted graphs. The space complexity is **O(VE)**. 
[V = number of vertices of the graph; E = number of edges of the graph]



## State of the Project Before GSoC

Currently there are no algorithms in pgRouting which compute Graph Metrics like  betweenness centrality, bandwidth etc.

## Deliverables

* Implementation of pgr_brandesBetweennessCentrality()
* Code with detailed and essential comments following the style guide and best practices
* User’s documentation of the function
* Basic pgTap test cases
* A wiki page detailing weekly progress
* Detailed report for the first and final evaluations



## Detailed Proposal 

[Detailed Proposal Link (Google Doc)](https://docs.google.com/document/d/1RAfzWgrFpuutzdVKyVAwk3D_xIdlG5MhGh0vdNkWTiQ/edit?pli=1#heading=h.7seqzqurgvux)

## Participants

| Title | GitHub Handle | Name |
| ----- | ------------- | ---- |
| 1st Mentor | TBD| TBD |
| 2nd Mentor | TBD | TBD |
| Student Developer | TBD | TBD |

# Timeline

## Community Bonding Period

* Introduce myself to the pgRouting mentor(s) and other community members
* Set up my development environment 
* Familiarize myself with the pgRouting codebase and development practices
* Learn pgTap and Boost Graph Library to help with the project 
* Setup wiki page for tracking weekly progress of the project
* Participate in community discussions, meetings, or forums to engage with the project
* Engage with PostgreSQL and PostGIS to gain more insight and comfort for working on the project


### Week -1

* Introduce myself to the pgRouting mentor(s) and other community members
* Set up my development environment 
* Setup wiki page for tracking weekly progress of the project'

### Week 0

* Familiarize myself with the pgRouting codebase, documentation and development practices
* Study the Boost Graph Library and Brandes algorithm implementation to help with the project 
* Go through training videos provided during the application period


## First Coding Period

### Week 1

* Start designing pgr_brandesBetweennessCentrality()
* Prepare basic framework for C,C++,sql code

***

### Weekly Report

Pull Request of the week: [#378](https://github.com/pgRouting/GSoC-pgRouting/pull/378)

* Report Email [OSGeo Discourse](https://discourse.osgeo.org/t/gsoc-2024-week-1-report-pgrouting-implementing-brandes-betweenness-centrality/30676)

* What I got done this week?
- [x] Attended weekly meeting on Meeting on May 27th 2024
- [x] Changed the name of the function from ```pgr_bradesBetweennessCentrality``` to just ```pgr_centrality```
- [x] Added some of the necessary files for implementing ```pgr_centrality```.
  - [x] ```doc/metrics/``` - CMakeLists.txt,  metrics-family.rst,  pgr_centrality.rst
  - [x] ```docqueries/metrics``` - CMakeLists.txt,  doc-centrality.result,  doc-centrality.test.sql,  test.conf
  - [x] ```sql/metrics``` - CMakeLists.txt, _centrality.sql,  centrality.sql  
  - [x] ```src/metrics``` - CMakeLists.txt, centrality.c, centrality_driver.cpp
  - [ ] ```include/drivers``` - Was not sure about what to add since there were two allpairs folders.
  - [ ] ```pgtap/metrics``` - Did not add as I wont be working on it just yet and I was unsure about what files I had to add.
- [x] Modified the files in the sql/ and src/ directories (licenses and function names)
- [x] Added metrics to configuration.conf
- [x] Studied BGL's Brandes Algorithm for Betweenness Centrality and wrote a small code snippet for it on the sample data.[(Link)](https://github.com/bedupako12mas/pgRouting-Sample-Data/tree/main)

* What I Plan on doing next week?
  * Finishing up the basic code skeleton by adding the relevant driver files and pgtap files.
  * Start working on sample test cases for the documentation and on the documentation

* Am I Blocked on anything? 
  * The job that I have right now has me working 12 hour shifts (can be night shifts later on) on a 20 days on and 10 days off split. So the hours that I put in might not be enough right now as I am getting used to the work culture and schedule. I will restructure the deliverables such that I do most of the work during those 10 days off and hit the mid term evaluation goals on time. 
Luckily, I will have my holidays from June 15th and will be able to dedicate more time to cover up for the previous weeks.


***

### Week 2

* Create basic framework for tests and documentation
* Start implementing pgr_brandesBetweennessCentrality()

***

### Weekly Report

Pull Request of the week: [#383](https://github.com/pgRouting/GSoC-pgRouting/pull/383)

* Report Email [[OSGeo Discourse]](https://discourse.osgeo.org/t/gsoc-2024-week-3-report-pgrouting-implementing-brandes-betweenness-centrality/30776)

* What I got done this week?
- [x] Attended weekly meeting on 3rd June 2024
- [x] Worked on and added documenation in pgr_centrality.rst
- [x] Studied the codebase to make docqueries work.
- [x] Merged remote tracking branch pgrouting develop into centrality-week2
- [x] Added remaining necessary file to make the code compile
  - [x]  include/drivers/metrics/centrality_driver.h
- [x] Adjusted centrality.c
- [x] worked on documentation specifically on pgr_centrality.rst
- [ ] Start implementing pgr_centrality()
  - This week I couldn't work a lot due to frequent power cuts in Pune due to the heavy rainfall. 

* What I Plan on doing next week?
  * Finishing up the basic code skeleton by adding the relevant driver files and pgtap files.
  * Start working on sample test cases for the documentation and on the documentation
  * Get the docqueries to work
  * Fix the problems in the code from the first two pull requests

* Am I Blocked on anything? 
  * The job that I have right now has me working 12 hour shifts (can be night shifts later on) on a 20 days on and 10 days off split. So the hours that I put in might not be enough right now as I am getting used to the work culture and schedule. **All the time lost and work not done will be compensated in the following two weeks as I have days off from work starting from 13th June 2024 till 22nd June 2024.**

***

### Week 3

* Read data from user (postgresql)
* Start creating pipeline to process SQL data to C function

***

### Weekly Report

Pull Request of the week: [[386]](https://github.com/pgRouting/GSoC-pgRouting/pull/386)

* Report Email [[OSGeo Discourse]](https://discourse.osgeo.org/t/gsoc-2024-week-3-report-pgrouting-implementing-brandes-betweenness-centrality/30794)

* What I got done this week?
- [x] Attended weekly meeting on 10th June 2024
- [x] Created an ```include/metrics/centrailty.hpp```
- [x] Worked on ```include/metrics/centrality.hpp```


* What I Plan on doing next week?
  * Finish up ```centrality.hpp```
  * Start working on the C and SQL portions of the code
  * Work on docqueries and docs if possible

* Am I Blocked on anything? 
  * I am free this week as I am on vacation. I will be leaving for Abu Dhabi on June 23rd (Sunday) and apart from that there are no other commitments.

***

### Week 4

* Finish data pipeline from SQL to C function 
* Write helper class and wrappers
* C driver to use Boost C++ function 

***

### Weekly Report

Pull Request of the week: [[388]](https://github.com/pgRouting/GSoC-pgRouting/pull/388/commits) 

* Report Email [[OSGeo Discourse]](https://discourse.osgeo.org/t/gsoc-2024-week-4-report-pgrouting-implementing-brandes-betweenness-centrality/30848)

* What I got done this week?
- [x] Attended weekly meeting on 17th June 2024
- [x] remove any reference to floydWarshall or johnson in the betweenness centrality code
- [x] work on ```include/metrics/centrality.hpp``` to make the code compile
- [ ] change centrality to betweennesscentrality
The code seemed to break everytime and I couldnt figure out the reason yet
- [ ] prepare docqueries with expected output
- [ ] adjust the C, C++ and sql code to generate the expected output
- [x] code should compile


* What I Plan on doing next week?
  * Comeplete whatever part remains from the above checklist and discuss the further course of action with my mentor

* Am I Blocked on anything? 
  * I now have regular "school" from 9 am to 5pm in Abu Dhabi (UTC +4:00). Apart from that I have no other commitments and will be able to work consistently from here on out.

***
### Week 5 

* Create  sql query examples
* Work on tasks for midterm evaluation submission 

***

### Weekly Report

Pull Request of the week: [[390]](https://github.com/pgRouting/GSoC-pgRouting/pull/390)

* Report Email [[OSGeo Discourse]](https://discourse.osgeo.org/t/gsoc-2024-week-5-report-pgrouting-implementing-brandes-betweenness-centrality/30891)

* What I got done this week?
- [x] changed centrality to betweennesscentrality
- [x] prepared docqueries with expected output
- [x] adjusted the C, C++ and sql code to generate the expected output


* What I Plan on doing next week?
  - minor changes to code to fix expected output problems
  - work on docqueries and documentation
  - clean and finish up code to provide basic pgRouting function ```_pgr_betweennessCentrality()``` with documentation as planned in the proposal. 

* Am I Blocked on anything? 
  * I now have regular "school" from 9 am to 5pm in Abu Dhabi (UTC +4:00). Apart from that I have no other commitments and will be able to work consistently from here on out.

***
### Week 6 

* Finalize the function and documentation
* Prepare report for first evaluation

***

### Weekly Report

Pull Request of the week: [[392]](https://github.com/pgRouting/GSoC-pgRouting/pull/392)

* Report Email [[OSGeo Discourse]](https://discourse.osgeo.org/t/gsoc-2024-week-6-report-pgrouting-implementing-brandes-betweenness-centrality/30920)

* What I got done this week?
- [x] Attended meeting on 2nd July 2024
- [x] change betweenness_centrality to centrality
- [x] change the name of docs from pgr_centrality.rst to pgr_betweennessCentrality.rst
- [x] Fix the code for directed graphs
- [x] change betweenesscentrality to betweennessCentrality
- [x]  Finish the docs and pgr_betweennessCentrality to experimental.rst 
- [x] finish docqueries
  - [x]  cleanup test.conf
  - [x]  write explicit, and implicit test cases for directed and undirected graphs
  - [x] for all docqueries test provide by-hand calculation


* What I Plan on doing next week?
  - work on feedback from the first evaluation

* Am I Blocked on anything? 
  * I now have regular "school" from 9 am to 5pm in Abu Dhabi (UTC +4:00). Apart from that I have no other commitments and will be able to work consistently from here on out.
***

## Second Coding Period

### Week 7

* Work on feedback from the first evaluation

***

### Weekly Report

Pull Request of the week: [[393] ](https://github.com/pgRouting/GSoC-pgRouting/pull/393)

* Report Email [[OSGeo Discourse]](https://discourse.osgeo.org/t/gsoc-2024-week-7-report-pgrouting-implementing-brandes-betweenness-centrality/30960)

* What I got done this week?
- [x] made minor changes to docs
- I was extremely sick for the past week and was barely able to work.


* What I Plan on doing next week?
  - work on feedback from the first evaluation
  - start working on pgTap tests.

* Am I Blocked on anything? 
  * I now have regular "school" from 9 am to 5pm in Abu Dhabi (UTC +4:00). Apart from that I have no other commitments and will be able to work consistently from here on out. I am also recovering from food poisoning and the flu. Things will get back on track by next week.
***
### Week 8

* Learn how to make pgTap tests
* Write meaningful pgTap tests

***

### Weekly Report

Pull Request of the week: [[396]](https://github.com/pgRouting/GSoC-pgRouting/pull/396)

* Report Email [[OSGeo Discourse]](https://discourse.osgeo.org/t/gsoc-2024-week-8-report-pgrouting-implementing-brandes-betweenness-centrality/30995)

* What I got done this week?
- [x]  added pgtap folder and types_check.pg

* I was extremely sick for the past week and was barely able to work. I am still recovering from the flu and food poisoning. Things will get back on track from Week 9 onwards

* What I Plan on doing next week?
  * start working on pgTap tests.
* Am I Blocked on anything?
  * I now have regular “school” from 9 am to 5pm in Abu Dhabi (UTC +4:00). Apart from that I have no other commitments and will be able to work consistently from here on out. I am also recovering from food poisoning and the flu. Things will get back on track by next week.

***

### Week 9

* Fix all bugs and documentation problems
* Create example queries for documentation using pgRouting Sample Data

***

### Weekly Report

Pull Request of the week: [[398]](https://github.com/pgRouting/GSoC-pgRouting/pull/398)

* Report Email [[OSGeo Discourse]](https://discourse.osgeo.org/t/gsoc-2024-week-9-report-pgrouting-implementing-brandes-betweenness-centrality/49595)

* What I got done this week?
  - [x] changed floydwarshall to betweennesscentrality in ```types_check.pg```
  - [x] added ```pgtap/metrics/betweenessCentrality/edge_cases.pg```
  - [x] added ```pgtap/metrics/betweenessCentrality/no_crash_test.pg```
  - [x] added ```pgtap/metrics/betweenessCentrality/inner_query.pg```
  - [x] all added pgTap tests pass (81/81)
  - [x] attended weekly meeting on July 22 2024

* What I Plan on doing next week?
  * Attend the weekly meeting with my mentor
  * Plan out further tests for my function
  * Update the wiki by the end of the week upto week 10

* Am I Blocked on anything?
  * I now have regular “school” from 9 am to 5pm in Abu Dhabi (UTC +4:00). Apart from that I have no other commitments and will be able to work consistently from here on out. I am also recovering from food poisoning and the flu. Things will get back on track by next week.

***

### Week 10

* Fix any remaining bugs and documentation problems

***

### Weekly Report

Pull Request of the week: [[399]](https://github.com/pgRouting/GSoC-pgRouting/pull/399)

* Report Email [[OSGeo Discourse]](https://discourse.osgeo.org/t/gsoc-2024-week-10-report-pgrouting-implementing-brandes-betweenness-centrality/49660)

* What I got done this week?
  - [x] Added all mandatory pgTap tests
  - [x] Removed all linting errors from ```include/metrics/betweennessCentrality.hpp```
  - [x] attended weekly meeting on July 29 2024


* What I Plan on doing next week?
  * Attend the weekly meeting with my mentor
  * Plan out further tests for my function
  * Update the wiki by the end of the week upto week 11

* Am I Blocked on anything?
  * I now have regular “school” from 9 am to 5pm in Abu Dhabi (UTC +4:00). Apart from that I have no other commitments and will be able to work consistently from here on out. I am also recovering from food poisoning and the flu. Things will get back on track by next week.

***

### Week 11

* Prepare PR to the develop branch to the main repository
* Prepare for finalizing the project and review the work

***

### Weekly Report

Pull Request of the week: [[402]](https://github.com/pgRouting/GSoC-pgRouting/pull/402)

* Report Email [[OSGeo Discourse]](https://discourse.osgeo.org/t/gsoc-2024-week-11-report-pgrouting-implementing-brandes-betweenness-centrality/49708)

* What I got done this week?
- [x] added comments
- [x] fixed all linting errors in driver code
- [x] all pgTap tests pass (90/90)
I was unable to communicate with my mentors due to an error with my gitter account and heavy workload in my job due to 10 hour oil rig drilling practicals and assessments.

* What I Plan on doing next week?
  * Attend the weekly meeting with my mentor
  * Plan out further course of action
  * Merge the function to the main pgRouting repository as an experimental function
* Am I Blocked on anything?
  * I now have regular “school” from 9 am to 5pm in Abu Dhabi (UTC +4:00). Apart from that I have no other commitments and will be able to work consistently from here on out. I am free this week and plan on finishing up the project this week

***

### Week 12

* Prepare final evaluation report and finish any remaining tasks
* Submit Final evaluation report

***

### Weekly Report

Pull Request of the week: [[403]](https://github.com/pgRouting/GSoC-pgRouting/pull/403)

* Report Email [[OSGeo Discourse]](https://discourse.osgeo.org/t/gsoc-2024-week-6-report-pgrouting-implementing-brandes-betweenness-centrality/30920)


* What I got done this week?
- [x] added comments
- [x] fixed all linting errors in driver code
- [x] all pgTap tests pass (90/90)
I was unable to communicate with my mentors due to an error with my gitter account and heavy workload in my job due to 10 hour oil rig drilling practicals and assessments.

* What I Plan on doing next week?
  * Attend the weekly meeting with my mentor
  * Plan out further course of action
  * Merge the function to the main pgRouting repository as an experimental function
* Am I Blocked on anything?
  * I now have regular “school” from 9 am to 5pm in Abu Dhabi (UTC +4:00). Apart from that I have no other commitments and will be able to work consistently from here on out. I am free this week and plan on finishing up the project this week

***

# Log of Pull Requests

Link to all the Pull Requests made in GSoC-pgRouting repository

| Pull Request | Description | Date | Status |
| ------------ | ----------- | ---- | ------ |
|    [#378](https://github.com/pgRouting/GSoC-pgRouting/pull/378)|    Week 1    | May  27 2024   |  Merged   |
|    [#383](https://github.com/pgRouting/GSoC-pgRouting/pull/383)|    Week 2    | June 03 2024   |  Merged   |
|    [#386](https://github.com/pgRouting/GSoC-pgRouting/pull/386)|    Week 3    | June 10 2024   |  Merged   |
|    [#388](https://github.com/pgRouting/GSoC-pgRouting/pull/388)|    Week 4    | June 17 2024   |  Merged   |
|    [#390](https://github.com/pgRouting/GSoC-pgRouting/pull/390)|    Week 5    | June 24 2024   |  Merged   |
|    [#392](https://github.com/pgRouting/GSoC-pgRouting/pull/392)|    Week 6    | July 01 2024   |  Merged   | 
|    [#393](https://github.com/pgRouting/GSoC-pgRouting/pull/393)|    Week 7    | July 15 2024   |  Merged   |
|    [#396](https://github.com/pgRouting/GSoC-pgRouting/pull/396)|    Week 8    | July 15 2024   |  Merged   |
|    [#398](https://github.com/pgRouting/GSoC-pgRouting/pull/398)|    Week 9    | July 15 2024   |  Merged   |
|    [#399](https://github.com/pgRouting/GSoC-pgRouting/pull/399)|    Week 10   | July 15 2024   |  Merged   |
|    [#402](https://github.com/pgRouting/GSoC-pgRouting/pull/402)|    Week 11   | July 15 2024   |  Merged   |
|    [#403](https://github.com/pgRouting/GSoC-pgRouting/pull/403)|    Week 12   | July 15 2024   |  WIP      | 


# Final Report

**Report Mail** - [[SoC]](https://lists.osgeo.org/pipermail/soc/2022-September/004965.html), [[pgrouting-dev]](https://lists.osgeo.org/pipermail/pgrouting-dev/2022-September/002322.html) (sent to these two mailing lists of OSGeo).

Hello everyone,

With GSoC coming to an end, I hereby present my final report of the work I have done over the past three months. It has been an amazing experience and great learning, working with the pgRouting community and mentors. This report follows the guidelines set by [Google](https://developers.google.com/open-source/gsoc/help/work-product) and [OSGeo GSoC Admins](https://lists.osgeo.org/pipermail/soc/2022-September/004962.html).

**Title:** Implement Cuthill-Mckee Ordering Algorithm for pgRouting by the Boost Graph Library

**Organisation:** pgRouting under OSGeo

**Abstract:** This GSoC project dealt with the implementation of one new Graph algorithm in pgRouting. The algorithm is described below:

- **Cuthill-Mckee Ordering:** It is an algorithm used to reduce the bandwidth of a graph by reordering the indices assigned to each vertex. The vertices are basically assigned a breadth-first search order, except that at each step, the adjacent vertices are placed in the queue in order of increasing degree. This algorithm is from the class of Sparse Matrix Ordering of Boost Graph Library.

It is used in a linear system of equations, can be used to reduce the size needed to store the sparse matrix, improve the usage of distributed memory, enhance data locality, in constraint satisfaction problems, etc. It is implemented in Boost Graph Library (BGL) as [`boost::cuthill_mckee_ordering`](https://www.boost.org/doc/libs/1_78_0/libs/graph/doc/cuthill_mckee_ordering.html). It is applicable for **undirected** graphs. It has a time complexity of O(m log(m)|V|) where m = max { degree(v) | v in V }.

**State of the Project Before GSoC:** pgRouting currently does not have this algorithm implemented. A single standard function does not exist for this ordering algorithm. This algorithm will be the first one from the Sparse Matrix Ordering family.

**The addition that my project brought to pgRouting:** The deliverables are code, documentation, documentation tests, and the pgTAP tests of the function.

**Potential Future Work:**

- The implementation of Cuthill-Mckee Ordering completes one algorithm out of five algorithms of the Boost Graph Library in pgRouting. In future, we can implement `King Ordering`, `Sloan Ordering`, `Minimum Degree Ordering`, etc.

Cuthill-Mckee Ordering has 3 versions defined in the Boost Graph Library. I have implemented the most practical version which is version 2. There are still left version 1 and version 3. If I will get time then I will definitely implement version 1 myself. It basically lets the user choose the starting vertex i.e. we have to give the starting vertex in the query of the Cuthill-Mckee ordering function. Whereas, version 2 finds the starting vertex itself.

**Links:**


- **Tags:**
    - Cuthill-Mckee Ordering (2022-shobhit162-cuthillMckeeOrdering-function): https://github.com/pgRouting/GSoC-pgRouting/releases/tag/2022-shobhit162-cuthillMckeeOrdering-function

- **Pull Requests:**
  - **Final Pull Request:** [(#2364)](https://github.com/pgRouting/pgrouting/pull/2364) Experimental Function - cuthillMckeeOrdering (https://github.com/pgRouting/pgrouting/pull/2364).

  - **Intermediate pull requests:** https://github.com/pgRouting/GSoC-pgRouting/pulls?q=is%3Apr+author%3Ashobhit162

- **Project Documentation (Wiki Page):** https://github.com/pgRouting/pgrouting/wiki/GSoC-2022-Implement-Cuthill-Mckee-Ordering-Algorithm-for-pgRouting-by-the-Boost-Graph-Library


I am so glad to be a part of the amazing GSoC and OSGeo communities. I have learned a lot during this period and I am sure that it will help me in my future development journey. I would be happy if my code proves beneficial to the community. Last but not the least, thank you everyone for the support!

Thanks and Regards,

Arun Thakur

# Community Bonding Period

### Week 0
* Report Email [[SoC]](https://discourse.osgeo.org/t/gsoc-2024-week-0-report-pgrouting-implementing-brandes-betweenness-centrality/28283) [[pgRouting-dev]](https://discourse.osgeo.org/t/gsoc-2024-week-0-report/28284)

* What I got done this week?
  * Finished Wiki setup
  * Went through brandes_betweenness_centrality documentation and ran code samples
  * Went through OSGeo pgRouting training videos
  * Setup the development environment

* What I Plan on doing next week?
  * Prepare basic framework for the C, C++, SQL code
  * start designing pgr_betweennessCentrality() (name to be finalized soon)

* Am I Blocked on anything? 
  * The job that I have right now has me working 12 hour shifts (can be night shifts later on) on a 20 days on and 10 days off split. So the hours that I put in might not be enough right now as I am getting used to the work culture and schedule. I will restructure the deliverables such that I do most of the work during those 10 days off and hit the mid term evaluation goals on time. I will keep the mentors posted on any updates I have which may affect my work with feasible alternatives for both the mentors and I. The work will not be compromised upon and all the deliverables will be completed on time.

* Meetings attended this week:
  * **May 19th 2024**: File structure and implementation details, basic output testing and pgtap tests were discussed

### Week -1 

* Report Email [[SoC]](https://discourse.osgeo.org/t/gsoc-2024-week-1-report-pgrouting-implementing-brandes-betweenness-centrality/28276) 
 [[pgRouting-dev]](https://discourse.osgeo.org/t/gsoc-2024-week-1-report/28277)

* What I got done this week?
  * Finished up cleaning up the Wiki template and started filling in the relevant fields.
  * Finished filling up the OSGeos wiki for OSGeo-GSoC 2024.

* What I Plan on doing next week?
  * Finish up and streamline the wiki and weekly reports.
  * Go through and study BGL documentation for brandes betweenness centrality and run samples.
  * Go through pgRouting docs and the entire study material videos provided during the applications period. ([Link to Training Videos](https://video.osgeo.org/c/pgrouting_gsoc/videos?s=1))  
  * Start planning how to implement pgr_brandesBetweennessCentrality() and the work for the coding period starting from next week
  * Create my own branch (from develop/upstream)
  * Plan out how to structure my weeks and daily routine to meet the Mid-Term Evaluation deliverables

* Am I Blocked on anything? 
  * The job that I have right now has me working 12 hour shifts (can be night shifts later on) on a 20 days on and 10 days off split. So the hours that I put in might not be enough right now as I am getting used to the work culture and schedule. I will restructure the deliverables such that I do most of the work during those 10 days off and hit the mid term evaluation goals on time. I will keep the mentors posted on any updates I have which may affect my work with feasible alternatives for both the mentors and I. The work and meetings will not be compromised upon and all the deliverables will be completed on time.

* Meetings attended this week:
  * **May 13th 2024**: Introductory meeting and briefing upon basic tasks to do after missing the first meeting on **May 6th** (missed by me)

### Tasks

TBD

# References

TBD