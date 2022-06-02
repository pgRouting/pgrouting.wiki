Table of Contents
=================

   * [Proposal](#proposal)
      * [Brief Description](#brief-description)
      * [State of the Project Before GSoC](#state-of-the-project-before-gsoc)
      * [Benefits to the Community](#benefits-to-the-community)
      * [Deliverables](#deliverables)
      * [Detailed Proposal](#detailed-proposal)
   * [Participants](#participants)
   * [Timeline](#timeline)
      * [Community Bonding Period (May 20th - June 12th)](#community-bonding-period-may-20th---june-12th)
      * [First Coding Period (June 13th - July 24th)](#first-coding-period-june-13th---july-24th)
         * [Week 1 (June 13th - June 19th)](#week-1-june-13th---june-19th)
         * [Week 2 (June 20th - June 26th)](#week-2-june-20th---june-26th)
         * [Week 3 (June 27th - July 3rd)](#week-3-june-27th---july-3rd)
         * [Week 4 (July 04th - July 10th)](#week-4-july-04th---july-10th)
         * [Week 5 (July 11th - July 17th)](#week-5-july-11th---july-17th)
         * [Week 6 (July 18th - July 24th)](#week-6-july-18th---july-24th)
      * [Second Coding Period (July 25th - September 04th )](#second-coding-period-july-25th---september-04th)
         * [Week 7 (July 25th - July 31st)](#week-7-july-25th---july-31st)
         * [Week 8 (August 01st - August 07th)](#week-8-august-01st---august-07th)
         * [Week 9 (August 08th - August 14th)](#week-9-august-08th---august-14th)
         * [Week 10 (August 15th - August 21st)](#week-10-august-15th---august-21st)
         * [Week 11 (August 22nd - August 28th)](#week-11-august-22nd---august-28th)
         * [Week 12 (August 29th - September 04th)](#week-12-august-29th---september-04th)
   * [Log of Pull Requests](#log-of-pull-requests)
   * [Slides](#slides)
   * [Final Report](#final-report)
   * [Weekly Reports](#weekly-reports)
      * [Second Coding Period (July 25th - September 4th)](#second-coding-period-july-25th---september-4th-1)
         * [Week 12 (August 29th - September 4th)](#week-12-august-29th---september-4th-1)
         * [Week 11 (August 22nd - August 28th)](#week-11-august-22nd---august-28th-1)
         * [Week 10 (August 15th - August 21st)](#week-10-august-15th---august-21st-1)
         * [Week 9 (August 8th - August 14th)](#week-9-august-8th---august-14th-1)
         * [Week 8 (August 1st - August 7th)](#week-8-august-1st---august-7th-1)
         * [Week 7 (July 25th - July 31st)](#week-7-july-25th---july-31st-1)
      * [First Coding Period (June 7th - July 11th)](#first-coding-period-june-7th---july-11th-1)
         * [Week 6 (July 18th - July 24th)](#week-6-july-18th---july-24th-1)
         * [Week 5 (July 11th - July 17th)](#week-5-july-11th---july-17th-1)
         * [Week 4 (July 4th - July 10th)](#week-4-july-4th---july-10th-1)
         * [Week 3 (June 27th - July 3rd)](#week-3-june-27th---july-3rd-1)
         * [Week 2 (June 20th - June 26th)](#week-2-june-20th---june-26th-1)
         * [Week 1 (June 13th - June 19th)](#week-1-june-13th---june-19th-1)
      * [Community Bonding Period ((May 20th - June 12th)](#community-bonding-period-may-20th---june-12th-1)
         * [Tasks](#tasks)
         * [Meeting Discussions](#meeting-discussions)
      * [Pre-Bonding Period (March 07th - April 19th)](#pre-bonding-period-march-07th---april-19th)
   * [References](#references)

# Proposal

## Brief Description

Vrprouting is a subsection of pgrouting that deals with vehicle routing problems for now. In the long run Vrprouting aims to become the one-stop for all kinds of optimization functions. In this project google OR-tools needs to be integrated with vrprouting.

Google OR is an open-source software suite that can solve optimization problems such as these. The aim of this project is to use Google OR functions and wrap it up with Vrprouting functions to solve the above-mentioned problem

## State of the Project Before GSoC

Currently, in Vrprouting, Vehicle routing optimization functions with various constraints have been implemented and are in the experimental stage. No functions related to scheduling, linear optimization and bin packing have been implemented.

## Benefits to the Community

Adding google-or tools functionalities have multiple benefits:
- Bin packing algorithm can be used to find the optimum way to fill items into various trucks/vehicles
- Knapsack problem can be used to find optimum ways of organising your items
- Schedule employees in multiple shifts, subject to a complex set of constraints and staffing requirements. 
- In the future, one can extend existing implemented google or-tools functions to more functions and libraries and improve Vrprouting. 

## Deliverables

- Implementation of Boost::hawick_circuits , Boost::hawick_unique_circuits function
- SQL Queries to run the implemented function with self-documentation
- Users' Documentation of the function
- pgTap test cases
- Wiki page of the function

If time permits
- Extending the or-tools scheduling library to other algorithms like the “Job shop problem” function signature would be vrp_or_job_shop_scheduler.
- Additional pgTAP tests and unit tests.


## Detailed Proposal 

[Detailed Proposal in Google Doc](https://docs.google.com/document/d/1ixBrjCdr7PRby4xs1tdVVUVsCZ1teZ2aQAWihmhjrfU/edit?usp=sharing)

## Participants

| Title | GitHub Handle | Name |
| ----- | ------------- | ---- |
| 1st Mentor | [@cvvergara](https://github.com/cvvergara) | Celia Virginia Vergara Castillo |
| 2nd Mentor | [@krashish8](https://github.com/krashish8) | Ashish Kumar
| Student Developer | [@Manas23601](https://github.com/Manas23601) | Manas Sivakumar |

# Timeline

## Community Bonding Period (May 20th - June 12th)

- Get to know my mentors and other members of Pgrouting. 
- Understand the coding principles and application development process of the Pgrouting community.
- Understand the existing code and available implementation to find suitable measures to improve them.
- Explore the Google OR functionalities to a greater depth
- Set up a local development environment for myself.
- Learn more about PostGIS and Postgresql.
- Learn how to write a PgTAP.

## First Coding Period (June 13th - July 24th)

### Week 1 (June 13th - June 19th)

- Create a basic skeleton for vrp_or_employee_scheduler
- Set up a blog for weekly reports 

### Week 2 (June 20th - June 26th)

- Create a basic skeleton for user’s documentation, pgtaps, SQL code. Understanding Google Or tools terminology

### Week 3 (June 27th - July 03rd)

- Modularizing the or-tools optimization code into functions(constraints, variable).
- Building and running the functions in Vrprouting

### Week 4 (July 04th - July 10th)

- Create the necessary class wrappers for the functions.

### Week 5 (July 11th - July 17th)

- Transforming the solution computed to suitable containers for PostgreSQL

### Week 6 (July 18th - July 24th)

- Testing the function using sample pgtap’s. Preparation of first coding period report

## Second Coding Period (July 25th - September 04th)

### Week 7 (July 25th - July 31st)

- Create a basic skeleton for vrp_or_knapsack_0_1
- Create a basic skeleton for vrp_or_mulitple_knapsack_0_1
- Create a basic skeleton for vrp_or_bin_packing
- Create a basic skeleton for user’s documentation, pgtaps, SQL code.

### Week 8 (August 01st - August 07th)

- Building and running the code in Vrprouting

### Week 9 (August 08th - August 14th)

- wrappers the implemented functions using SQL commands.

### Week 10 (August 15th - August 21st)

- Transforming the solution computed to suitable containers for PostgreSQL

### Week 11 (August 22nd - August 28th)

- Testing the functions using sample pgtap’s.
- Proof-checking the blog

### Week 12 (August 29th - September 04th)

- Preparation of the final report

# Log of Pull Requests

To be added.

# Slides

To be added.

# Final Report

To be added.

# Weekly Reports

To be added.

## Community Bonding Period (May 20th - June 12th)


### Tasks

- [x] Request writing access to the OSGeo wiki, for editing all info related to my project.
- [x] Set up the development environment.
- [x] Interact with mentors, introduce myself to the community, and actively get involved in the discussion.
- [x] Set up a wiki page to keep track of weekly progress.
- [ ] Add a wiki link to OSGeo's accepted student's wiki page.
- [x] Studied GSoC students guide and the OSGeo recommendations for students.
- [ ] Introduce myself and my project on OSGeo's SOC and pgrouting-dev mailing list.
- [ ] Get familiar with pgRouting’s development style. Understand expected coding, documentation, and testing standards set by pgRouting.
- [ ] Develop a better understanding of PostgreSQL, PostGIS, Pl/pgSQL, and how they interact with pgRouting.
- [ ] Learn to create unit tests using pgTAP.
- [X] Created a public repository [`GSoC-pgRouting`](https://github.com/nitishchauhan0022/GSoC-pgRouting) where all my works are reflected in the GSoC period.
- [x] Learned how and where to create Pull Request, merge and how to commit, etc.
- [ ] Created a new branch named [`to be made`] in the GSoC-pgRouting repository, where I will be merging all the Pull Requests.

## Meeting Discussions

To be added.

## Pre-Bonding Period (March 07th - April 19th)

- [Task 1: Intent of application](https://github.com/pgRouting/GSoC-pgRouting/issues/194#issuecomment-1013667557)
- [Task 2: Experience with GitHub & Git](https://github.com/pgRouting/GSoC-pgRouting/issues/194#issuecomment-1013689219)
- [Task 3: Build locally pgRouting](https://github.com/pgRouting/GSoC-pgRouting/issues/194#issuecomment-1013843515)
- [Task 4: Get familiar with C++](https://github.com/pgRouting/GSoC-pgRouting/issues/194#issuecomment-1019266482)
- [Task 5: Get familiar with pgRouting](https://github.com/pgRouting/GSoC-pgRouting/issues/194#issuecomment-1019347225)

# References

- [Code tutorials with solutions in Jupiter notebook:](https://developers.google.com/optimization/examples)
- [Google OR tools Documentation](https://developers.google.com/optimization).
- [Vrprouting Official documentation](https://vrp.pgrouting.org/v0/en/index.html)
- [Bin packing](https://en.wikipedia.org/wiki/Bin_packing_problem)
