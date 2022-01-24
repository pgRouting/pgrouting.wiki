## pgRouting's GSoC Ideas for 2022

This page is always a work in progress because we admit new ideas!

Table of Contents
=================

* [pgRouting's GSoC Mentors:](#pgroutings-gsoc-mentors)
* [Introduction](#introduction)
  * [Important](#important)
* [Summary of Ideas](#summary-of-ideas)
  * [Completed in prior years](#completed-in-prior-years)
  * [How to get started](#how-to-get-started)
* [pgRouting application requirements](#pgrouting-application-requirements)
* [Details of Ideas](#details-of-ideas)


### pgRouting's GSoC Mentors:

Our mentors can mentor any project (unless otherwise stated).

| Name | 2022 Availability | Mentor Years | Other
|-----|----|-----|-----| 
[Stephen Woodbridge](https://github.com/woodbri)|  | 2009~2014 | Retired Ex-PSC
[Daniel Kastl](https://github.com/dkastl) | YES | 2009~2021 | PSC
[Vicky Vergara](https://github.com/cvvergara)| YES  | 2015~2021 | PSC
[Rohith Reddy](https://github.com/iamrohith94)|  | 2017~2018 | GSoC-student 2016 + PSC
[Cayetano Benavent](https://github.com/cayetanobv)|  | 2018~2020 | PSC
[Vidhan Jain](https://github.com/vidhan13j07)|  | 2018 | GSoC-student 2017
[Sourabh Garg](https://github.com/codesg)|  | 2019 | GSoC-student 2018
[Aasheesh Tiwari](https://github.com/aasheesht)|  | 2020 | GSoC-student 2018
[Rahul Chauhan](https://github.com/rahulworld)|  | 2021 | GSoC-student 2017, 2018
[Ashraf Hossain](https://github.com/ashrafroni)|  | 2021 | GSoC-student 2009, 2011
[Ashish Kumar](https://github.com/krashish8)| YES |  | GSoC-student 2020, 2021
[Veenit Kumar](https://github.com/veenits123)| YES |  | GSoC-student 2021

# Introduction

So you are interested in becoming a Google Summer of Code student? This is great! but what should you do to improve your chances of being selected? We recommend reading

* [OSGeo's GSoC Recommendations for Students](https://wiki.osgeo.org/wiki/Google_Summer_of_Code_Recommendations_for_Students) and
* [pgRouting application requirements](#pgrouting-application-requirements) to start with.

**Remember to be proactive**

* Pick a bug or ask for one and work on fixing it so you learn the product and development environment
* Discuss your ideas on the [pgrouting-dev list](http://lists.osgeo.org/mailman/listinfo/pgrouting-dev)
* The best GSoC idea is **YOUR idea**! something that you are really interested in developing.

We like contributions on the pgRouting's products:

* osm2pgrouting (C++ & SQL)
* pgRouting (C & C++ & SQL)
* vrpRouting (C & C++ & SQL)
* pgroutingLayers for Qgis (python 3 & SQL)

## Important
* Number of projects to be accepted is based on mentor availability
* Review the [timeline](https://summerofcode.withgoogle.com/how-it-works/#timeline)
* Regardless of the product, in order for the mentors to consider the proposal, 
the [pgrouting application requirements](#pgrouting-application-requirements) must be finished and well documented inside the proposal.
  * Help for finishing these tasks will be provided by a mentor in pgrouting's [gitter channel](https://gitter.im/pgRouting/pgrouting)
  * It is not forbidden that you guide each other
  * It is forbidden to copy/paste from each other's proposal.
  * It is forbidden to copy/paste from a past year's proposal.


# Summary of Ideas

To give you an idea about possible pgRouting GSoC **ideas** that can be worked:

| # | Title | Description
|---|-----|-----|
|1|Add functionality to pgRoutingLayer plugin |[Design & implement](#details-of-idea-1)
|2|GRAPH C++ Boost graph algorithms |[Set up the algorithms to be used with pgRouting](#details-of-idea-2)
|3| | 
|4| | 
|5| | 
|6| ... | ...

**Other ideas?** We are always interested in other ideas that potential students want to present. So please don't be shy, contact the pgrouting-dev mailing list and introduce yourself and your idea.


## Completed in prior years
See a list of projects on [pgRouting's Google Summer of Code site](https://github.com/pgRouting/pgrouting/wiki/Google-Summer-of-Code).

## How to get started
If you're interested, you should introduce yourself and your project idea on the [pgRouting Developer mailing list](http://lists.osgeo.org/mailman/listinfo/pgrouting-dev) and [pgrouting's gitter channel](https://gitter.im/pgRouting/pgrouting). Read our wiki pages for developers and debugging and ask for [help](https://gitter.im/pgRouting/pgrouting) if you get stuck.

# pgRouting application requirements

## Task 1: Intent of application

* Open an issue on [GSoC-pgRouting](https://github.com/pgRouting/GSoC-pgRouting) repository.  
Put the following Content inside the Issue:
```
- [ ] Intent of application 
- [ ] Experience with GitHub & Git
- [ ] Build locally pgRouting
- [ ] Get familiar with C++
- [ ] Get familiar with pgRouting
```

For the Intent of Application, please write a paragraph about yourself in a comment of this issue.

## Task 2: Experience with GitHub & Git
Create a new issue on your fork with the following content:
```
- [ ] Fork the [GSoC-pgRouting](https://github.com/pgRouting/GSoC-pgRouting) repository
- [ ] activate issues in your fork
- [ ] open an issue in your fork and put this content on the issue
- [ ] Clone your fork repository in your computer
- [ ] Create remote named `upstream` pointing to https://github.com/pgRouting/GSoC-pgRouting
- [ ] checkout to the `develop` branch of `upstream`
- [ ] create new branch with name `<your-git-nick>-test`
- [ ] Edit `doc/src/pgRouting-introduction.rst` and put your name on contributor
- [ ] push the newly created branch with the change 
- [ ] Create a pull request to https://github.com/pgRouting/GSoC-pgRouting
- [ ] put link of the PR and of the issue on a comment on the issue you created on [GSoC-pgRouting](https://github.com/pgRouting/GSoC-pgRouting) repository
```
Note: The pull request will not be honored, it is just for testing your skills using Git/GitHub

## Task 3: Build locally pgRouting

Create a new issue on your fork with the following content:
```
- [ ] Install requirements
  * Look in the documentation what are the requirements
- [ ] Copy/Paste in a comment of this issue the compilation
- [ ] Put the link of this issue on a comment of the issue of task 1
```

## Task 4: Get familiar with C++
Create a new issue on your fork with the following content:
```
- [ ] https://www.youtube.com/watch?v=eidEEmGLQcU
  - [ ] Make Report
- [ ] https://www.youtube.com/watch?v=u5senBJUkPc
  - [ ] Make Report
- [ ] https://www.youtube.com/watch?v=YnWhqhNdYyk
  - [ ] Make Report
- [ ] https://www.youtube.com/watch?v=1OEu9C51K2A
  - [ ] Make Report
- [ ] https://www.youtube.com/watch?v=xnqTKD8uD64
  - [ ] Make Report
- [ ] https://www.youtube.com/watch?v=86xWVb4XIyE
  - [ ] Make Report
- [ ] Put the link of this issue on a comment of the issue of task 1
```
View the videos and make a:
- one page  
- handwritten  
report of each one, Take a picture and add the picture of the report in a comment

## Task 5:  Get familiar with pgRouting
Create a new issue on your fork with the following content
```
- [ ] Follow the [workshop](https://workshop.pgrouting.org/2.6/en/index.html) up to chapter 8
- [ ] Use OSGeoLive or your own computer
- [ ] Instead of `city_routing` use `<your-git-nick>-routing`
- [ ] Make 3 screenshots of your work, make sure that `<your-git-nick>-routing` is visible
- [ ] Put the link of this issue on a comment of the issue of task 1
```

## Adding a section to your proposal
The section must contain the links to the 5 issues and to the pull request

# Details of Ideas
* [Details of idea 1](#details-of-idea-1)
* [Details of idea 2](#details-of-idea-2)


## Details of idea 1
**Add functionality to the pgRoutingLayer**

Currently, there are only these [supported functions](https://github.com/pgRouting/pgRoutingLayer/blob/master/pgRoutingLayer.py#L53)

The [latest documentation](https://docs.pgrouting.org/latest/en/index.html) has many more functions that can be added to the pgRoutingLayer plugin.

Many of the functions work in a similar way. For example the `pgr_fooCost` work similarly

In your proposal:
* You will determine at least 3 similar functions that are not yet implemented on pgRoutingLayer.
* Include reasons why you think the functions are similar.
* The details of the idea will be in the form of Proposed User's Documentation.

### Notes:
From this [list](https://github.com/pgRouting/pgrouting/blob/develop/sql/sigs/pgrouting--3.2.sig) of installed functions ignore the ones that start with `_` those are internal functions and are not API to the user of pgRouting.

Consider that at the expected products at the end of GSoC are:

- Self Documented Code
- User's Documentation
- Comments on code when needed

Languages needed for this idea: python3, SQL

## Details of idea 2
From [Boost Graph 1.56](http://www.boost.org/doc/libs/1_56_0/libs/graph/doc/table_of_contents.html) which is the official minimum version since v3.2. In section 22 (Algorithms), there is a list of algorithms from where:
* Sparse Matrix Ordering Algorithms 
* Graph Metrics 
* and many more sections  
Have algorithms not yet been implemented on pgRouting


For the proposal choose **One Algorithm** that is not yet implemented on pgRouting
The proposal must include:
- All requirements from GSoC
- All requirements from OSGeo
- The details of the algorithm need to have
  - Section: Testing data
  - Section: Proposed Documentation


Consider that the expected products at the end of GSoC are:
- Self Documented Code
- User's Documentation
- Simple pgtap tests

### Section: testing data
The section must have the following statements
- Link to the Boost example
- CREATE
- INSERT
- SELECT 
- A drawing representing the created graph (can be hand made as Graphs do not have geometries)

That will allow mentors to test data

### Section: Proposed Documentation

Try to make it look like a pgRouting function documentation

### Notes
Normally the Boost algorithms come with an example, base your proposal on that example's graph
Example:
[From](https://www.boost.org/doc/libs/1_56_0/libs/graph/example/king_ordering.cpp)
You would need to `CREATE TABLE foo ...` and `INSERT INTO foo ...` a PostgreSQL/pgRouting representation of the [graph](https://www.boost.org/doc/libs/1_56_0/libs/graph/example/king_ordering.cpp) in the example (remember that on C/C++ counting start from 0, but on PostgreSQL counting start from 1)
```
      Pair edges[14] = { Pair(0,3), //a-d    in PostgreSQL -> (1,4)
                     Pair(0,5),  //a-f
                     Pair(1,2),  //b-c
...
                     Pair(5,7),  //f-h
                     Pair(6,7) }; //g-h 
```

Then test that the query can be executed and give a result with `pgr_dijkstra`:
```
SELECT * FROM pgr_dijkstra('SELECT * FROM foo', 1, 7);
``` 
.


