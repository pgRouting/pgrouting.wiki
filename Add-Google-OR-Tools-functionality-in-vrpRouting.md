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
| 1st Mentor | [@cvvergara](https://github.com/cvvergara)] | Celia Virginia Vergara Castillo |
| 2nd Mentor | [@krashish8](https://github.com/krashish8) | Ashish Kumar
| Student Developer | [@Manas23601](https://github.com/Manas23601) | Manas Sivakumar |

# Timeline

## Community Bonding Period (May 20th - June 12th)

- Setting up the Development Environment
- Implementing dummy functions for better understanding.
- Introduce myself to the community and active involvement in healthy discussions
- Learning pgTap, BGL, and understanding the standard process in developing pgRouting.
- Wiki page for tracking the progress of the project.

## First Coding Period (June 13th - July 24th)

### Week 1 (June 13th - June 19th)

- Basic Skeleton for documentation and tests
- Code skeleton Of SQL, C, and C++ code

### Week 2 (June 20th - June 26th)

- Design `pgr_hawick_circuit( )` function
- Design `pgr_hawick_circuit_unique( )` function
- Necessary class wrappers for the Boost function

### Week 3 (June 27th - July 03rd)

- Reading data from user
- SQL query

### Week 4 (July 04th - July 10th)

- Pipeline to process data from SQL query to C function
- C driver to use the c++ boost function

### Week 5 (July 11th - July 17th)

- Implementing `pgr_hawick_circuit()` & `pgr_hawick_unique_circuit()`
- Helper Functions

### Week 6 (July 18th - July 24th)

- Finalizing the proposed function to get the solution
- Preparing the First coding report

## Second Coding Period (July 25th - September 04th)

### Week 7 (July 25th - July 31st)

- Work on the feedback as provided from the First Evaluation
- Bug fixing
- Preparing second coding period Synopsis

### Week 8 (August 01st - August 07th)

- Internal tests for pgr_hawick_circuits and pgr_hawick_unique_circuits
- No server crash test
- pgTap Unit tests.

### Week 9 (August 08th - August 14th)

- Developer and User’s Documentation
- Suitable Query using sample data on pgRouting documentation.

### Week 10 (August 15th - August 21st)

- Fixing remaining bugs, tests and documentation details
- Wiki page 

### Week 11 (August 22nd - August 28th)

- Preparing for Final Delivery
- Integrating to develop branch in the main repository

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

- [Task 1: Intent of application](https://github.com/pgRouting/GSoC-pgRouting/issues/203)
- [Task 2: Experience with GitHub & Git](https://github.com/nitishchauhan0022/GSoC-pgRouting/issues/1)
  - [Link of PR](https://github.com/pgRouting/GSoC-pgRouting/pull/205)
- [Task 3: Build locally pgRouting](https://github.com/nitishchauhan0022/GSoC-pgRouting/issues/2)
- [Task 4: Get familiar with C++](https://github.com/nitishchauhan0022/GSoC-pgRouting/issues/3)
- [Task 5: Get familiar with pgRouting](https://github.com/nitishchauhan0022/GSoC-pgRouting/issues/4)

# References

1. https://www.boost.org/doc/libs/1_78_0/libs/graph/doc/hawick_circuits.html
2. https://www.boost.org/doc/libs/1_61_0/boost/graph/hawick_circuits.hpp
3. https://www.researchgate.net/publication/221440635_Enumerating_Circuits_and_Loops_in_Graphs_with_Self-Arcs_and_Multiple-Arcs
4. DOI:10.1137/0204007 Finding All the Elementary Circuits of a Directed Graph - Donald B. Johnson
5. https://www.baeldung.com/cs/path-vs-cycle-vs-circuit
6. [Enumeration of the Elementary Circuits of a Directed Graph (cornell.edu)](https://ecommons.cornell.edu/handle/1813/5941)
7. [Node importance ranking and scaling properties of some complex road networks](https://mro.massey.ac.nz/handle/10179/4490)
8. DOI:10.1145/362814.362819 An efficient search algorithm to find the elementary circuits of a graph
9. https://docs.pgrouting.org/2.4/en/sampledata.html
10. https://github.com/pgRouting/pgrouting
