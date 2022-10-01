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
         * [Week 3 (June 27th - July 3rd)](#week-3-june-27th---july-03rd)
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
   * [FOSS4G 2022 Presentation Slides](#foss4g-2022-presentation-slides)
   * [Final Report](#final-report)
   * [Community Bonding](#community-bonding-period-may-20th---june-12th-1)
      * [Tasks](#tasks)
      * [Meeting Discussions](#meeting-discussions)
   * [Pre-Bonding](#pre-bonding-period-march-07th---april-19th)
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

- Implementation of OR-Tools Bin Packing functions: `vrp_knapsack`, `vrp_multiple_knapsack` and `vrp_bin_packing`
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
| 1st Mentor | [@krashish8](https://github.com/krashish8) | Ashish Kumar
| 2nd Mentor | [@cvvergara](https://github.com/cvvergara) | Celia Virginia Vergara Castillo |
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

Introduction Mail : [GSoC22 Introduction](https://lists.osgeo.org/pipermail/soc/2022-June/004857.html)  
Community Bonding Report : [Community Bonding Report](https://lists.osgeo.org/pipermail/soc/2022-June/004863.html)


## First Coding Period (June 13th - July 24th)

### Week 1 (June 13th - June 19th)

- Create a basic skeleton for vrp_or_employee_scheduler
- Set up a blog for weekly reports

### Week 1 report

- Report Mail : [[SoC]](https://lists.osgeo.org/pipermail/soc/2022-June/004876.html), [[pgRouting-dev]](https://lists.osgeo.org/pipermail/pgrouting-dev/2022-June/002260.html)

- What did I get done this week?

    *  Created a branch **manas-2022** in the GSoC-pgRouting repository.
    *  Added My name as a contributor in vrpRouting-introduction.rst
    *  Made a Pull Request with the following changes. ([Pull Request](https://github.com/pgRouting/GSoC-pgRouting/pull/215))

- What do I plan on doing next week?

    *  Create a function skeleton for vrp_knapsack.
    *  Create a basic skeleton for doc and docqueries.

- Am I blocked on anything?

    * I was sick for the majority of last week so I couldn't focus on my week1 tasks. Now that I am fully recovered, I will finish my week1 tasks along with week 2.

--- 
### Week 2 (June 20th - June 26th)

- Create a basic skeleton for user’s documentation, pgtaps, SQL code
- Understanding Google Or tools terminology

### Week 2 Report:

- Report Mail : [[SoC]](https://lists.osgeo.org/pipermail/soc/2022-June/004883.html), [[pgRouting-dev]](https://lists.osgeo.org/pipermail/pgrouting-dev/2022-July/002269.html)

- What did I get done this week?
   
   * Deviated from Proposal's Timeline by first implementing the Bin Packing Functions. Will implement Employee Scheduler type if time permits
   * Discussion on function naming convention. Snake-style? Camel Style ?
   * Created a `SQL` function for `knapsack_0_1`. 
   * Configured CMake to process OR-Tools
   * Created empty placeholders for `doc`, `docqueries`, and `src` files for knapsack
   * Looked at Google OR-tools terminology
   * Learned about pgTAPs
   * Made a Pull Request with the following changes. ([Pull Request](https://github.com/pgRouting/GSoC-pgRouting/pull/219))

- What do I plan on doing next week?
   * Figure out how to add the google OR-Tools library to vrpRouting

- Am I blocked on anything?
   * Didn't have a clear understanding of vrprouting's file structure.
   * Wasted a lot of time reading how postgresSQL works internally.

---
### Week 3 (June 27th - July 03rd)

- Modularizing the or-tools optimization code into functions(constraints, variable).
- Building and running the functions in Vrprouting

### Week 3 Report:

- Report Mail : [[SoC]](https://lists.osgeo.org/pipermail/soc/2022-July/004897.html), [[pgRouting-dev]](https://lists.osgeo.org/pipermail/pgrouting-dev/2022-July/002271.html)

- What did I get done this week?
   
   * [Design Challenge](https://github.com/pgRouting/GSoC-pgRouting/pull/225#issuecomment-1175063426): Function signature for knapsack and how Input parameters need to be passed. 
     - Both weights and values are arrays of integers.
     - A table has 2 columns [weight, value] and the data is fetched from an SQL query.
     - 2 separate tables for weight and value, run 2 separate SQL queries to fetch the data.
   * Going with Design 2 for now. Comparison with 1st approach is required in the future.
   * Created a driver file for `vrp_knapsack_0_1`.
   * Updated `doc` for `vrp_knapsack_0_1`.
   * Added OR-Tools C++ build Instructions for Ubuntu in Github Actions.
   * Experimented with different CMake Modules to add OR-Tools to vrpRouting such as.
     - [find_package()](https://cmake.org/cmake/help/latest/command/find_package.html)
     - [FetchContent()](https://cmake.org/cmake/help/latest/module/FetchContent.html)
     - [ExternalProject()](https://cmake.org/cmake/help/latest/module/ExternalProject.html)
   * Addressed Issues previously raised
   * Made a Pull Request with the following changes. ([Pull Request](https://github.com/pgRouting/GSoC-pgRouting/pull/225))

- What do I plan on doing next week?
   * Complete the driver functions for knapsack. Make necessary structs and SQL conversion functions.
   * Experiment with other CMake Modules to Integrate OR-Tools.
   * Use OR-tools library within vrpRouting.

- Am I blocked on anything?
   * None

- Resources:
    * [Integrating OR-Tools into another Super Project](https://github.com/or-tools/cmake_or-tools)
    * [Google OR-Tools CMake Documentation](https://github.com/google/or-tools/blob/stable/cmake/README.md)

---
### Week 4 (July 04th - July 10th)

- Create the necessary class wrappers for the functions.

### Week 4 Report:

- Report Mail : [[SoC]](https://lists.osgeo.org/pipermail/soc/2022-July/004905.html), [[pgRouting-dev]](https://lists.osgeo.org/pipermail/pgrouting-dev/2022-July/002275.html)

- What did I get done this week?

   * Updated knapsack driver file with new signature.
   * Working on Knapsack driver implementation with necessary structs.
   * Compiled OR-tools with vrpRouting CMake.
   * Experimented with [add_subdirectory()](https://cmake.org/cmake/help/latest/command/add_subdirectory.html) method in CMake.
   * Fixed Lint Errors on my code due to trailing white spaces and indentation mistakes.
   * Updated various developer tool scripts and adjusted them according to my local setup.
   * Made a Pull Request with the following changes. ([Pull Request](https://github.com/pgRouting/GSoC-pgRouting/pull/227))

- Hindrance working with OR-Tools CMake:

    * I was able to compile OR-Tools with `add_subdirectory` and `find_package` methods, the [Issue](https://github.com/pgRouting/GSoC-pgRouting/pull/227#issuecomment-1179690167) occurs when I try to use the OR-Tools Library as part of a vrpRouting function.
    * `find_package`: the location of the root .config file is required. It seems like the ortools.config file is unable to identify all the sub-dependencies .configs inside OR-Tools package and hence fails to work.
        - The target .configs were located in an another folder.
        - Attempted to manually add all the .configs by looping over the project repo. Failed to do so as I couldn't find any discernible pattern to exploit.
    * `add_subdirectory`: In this Method we compile the two projects separately and link them. This is similar to the approach followed in VROOM addition.
        - Although they were linked, the driver files inside OR-Tools wasn't unlike VROOM.
 
- What do I plan on doing next week?
   * Considering I have put two weeks of effort into compiling OR-Tools in vrpRouting with no fruitful results, I have decided to keep it aside for now, finish other works and circle back to it later.
   * Make knapsack function work without using ortools in knapsack driver

- Am I blocked on anything?
   * None

---
### Week 5 (July 11th - July 17th)

- Transforming the solution computed to suitable containers for PostgreSQL

### Week 5 Report:

- Report Mail : [[Soc]](https://lists.osgeo.org/pipermail/soc/2022-July/004913.html), [[pgRouting-dev]](https://lists.osgeo.org/pipermail/pgrouting-dev/2022-July/002279.html)

- What did I get done this week?

   * Minor Changes to Knapsack Function Signature in `sql` and `src`.
   * Updated `docqueries`.
   * Created necessary structs and SQL conversion functions in `c_common`, `c_types` and `include/driver`.
   * Completed Knapsack `src/driver` implementation.
   * Tested out knapsack function without ortools processing using `doc_queries_generator.pl` developer tool script.
   * Made a Pull Request with the following changes. ([Pull Request](https://github.com/pgRouting/GSoC-pgRouting/pull/229))

- What do I plan on doing next week?

   * Compile OR-tools with vrprouting OR-tools
   * Try to use ortools in knapsack driver

- Am I blocked on anything?
   * None

---
### Week 6 (July 18th - July 24th)

- Testing the function using sample pgtap’s. Preparation of first coding period report

### Week 6 Report:

- Report Mail : [[Soc]](https://lists.osgeo.org/pipermail/soc/2022-July/004919.html), [[pgRouting-dev]](https://lists.osgeo.org/pipermail/pgrouting-dev/2022-July/002283.html)

- What have I done this week?*
   
   * After contacting the official community of OR-Tools in [Discord](https://discord.com/invite/ENkQrdf). I realised the root cause of the error to be how the `abseil-cpp` dependency is compiled. apparently there seems to some C++ version discrepancy from my end when I compile.
   * By default, I compile with C++14 where as `abseil-cpp` at least requires C++17 and above.
   * Due to multiple C++ dialect requirements, `absl` and all it sub-dependencies failed for me.

- Huge Roadblock

  * Compiling OR-tools with CMake has proved to be a deadend for me. Considering I'm already half way done, I have decided to forsake all my efforts on compiling OR-Tools C++ and redirect my efforts to an alternate solution that is [PL/Python](https://www.postgresql.org/docs/current/plpython.html).
  * Switching to python from C++ for knapsack implementation.
  * Made a Pull Request with the following changes. ([Pull Request](https://github.com/pgRouting/GSoC-pgRouting/pull/236)).
- What do I plan to do next week?*

   * Convert knapsack c++ to python
   * figure out how to add python ortools to pgrouting requirements

- Am I blocked on anything?*

   * None

## Second Coding Period (July 25th - September 04th)

### Week 7 (July 25th - July 31st)

- Create a basic skeleton for vrp_or_knapsack_0_1
- Create a basic skeleton for vrp_or_mulitple_knapsack_0_1
- Create a basic skeleton for vrp_or_bin_packing
- Create a basic skeleton for user’s documentation, pgtaps, SQL code.

### Week 7 Report:

- Report Mail : [[SoC]](https://lists.osgeo.org/pipermail/soc/2022-July/004924.html), [[pgRouting-dev]](https://lists.osgeo.org/pipermail/pgrouting-dev/2022-July/002288.html)

- What have I done this week?*
   * Added plpython3u extension to vrpRouting wherever necessary except in Github Actions.
   * Learned how to use PL/Python. Made Sample functions demonstrating basic coding principles.
   * Implemented multiple_knapsack in PL/Python.
   * Implemented bin_packing in PL/Python
   * Converted knapsack from c++ to PL/Python.
   * Updated CMake. i.e no more `src` requirement for OR-Tools.
   * Made a Pull Request with the following changes. ([Pull Request](https://github.com/pgRouting/GSoC-pgRouting/pull/241))

- What do I plan to do next week?*

   * figure out how to compile ortools library in vrpRouting.
   * update Ubuntu Github action to build PL/Python extension.

- Am I blocked on anything?*

   * None

---
### Week 8 (August 01st - August 07th)

- Building and running the code in Vrprouting

### Week 8 Report:

- Report Mail : [[SoC]](https://lists.osgeo.org/pipermail/soc/2022-August/004931.html), [[pgRouting-dev]](https://lists.osgeo.org/pipermail/pgrouting-dev/2022-August/002291.html)

- What have I done this week?*
   * Error Handling in bin_packing, multiple_knapsack and knapsack.
   * Cleaned code.
   * Added plpython3u to build workflow
   * Made a Pull Request with the following changes. ([Pull Request](https://github.com/pgRouting/GSoC-pgRouting/pull/247))

- What do I plan to do next week?*

   * `pgTAPs`
   * Make necessary changes to tool scripts

- Am I blocked on anything?*

   * None
---
### Week 9 (August 08th - August 14th)

- wrappers the implemented functions using SQL commands.

### Week 9 Report:

 Report Mail : [[SoC]](https://lists.osgeo.org/pipermail/soc/2022-August/004941.html), [[pgRouting-dev]](https://lists.osgeo.org/pipermail/pgrouting-dev/2022-August/002302.html)

- What have I done this week?*
   * partially implemented no_crash_test and inner_query `pgTAP`.

- What do I plan to do next week?*

   * `pgTAPs`
   * Make necessary changes to tool scripts


- Am I blocked on anything?*

   * I was occupied with an urgent family issue.

---
### Week 10 (August 15th - August 21st)

- Transforming the solution computed to suitable containers for PostgreSQL

### Week 10 Report:

 Report Mail : [[SoC]](https://lists.osgeo.org/pipermail/soc/2022-August/004944.html), [[pgRouting-dev]](https://lists.osgeo.org/pipermail/pgrouting-dev/2022-August/002303.html)

- What have I done this week?*
   * `pgTAP` for ortools
     - no_crash_test
     - types_check
     - inner_query
   * Built Google OR-Tools in Github Actions.
   * Completed `docqueries` for knapsack, bin_packing and multiple_knapsack.
   * Partially completed Documentation.
   * Added a file in tool scripts to create and insert data into ortools tables.
   * Made a Pull Request with the following changes. ([Pull Request](https://github.com/pgRouting/GSoC-pgRouting/pull/252))

- What do I plan to do next week?*

   * Enhancements/bugs if any
   * Update Results and Inner Queries Tables in User's Documentation.
   * Create Final Pull Request

- Am I blocked on anything?*

   * None

---
### Week 11 (August 22nd - August 28th)

- Testing the functions using sample pgtap’s.
- Proof-checking the blog

### Week 11 Report:

- Report Mail : [[SoC]](https://lists.osgeo.org/pipermail/soc/2022-August/004951.html), [[pgRouting-dev]](https://lists.osgeo.org/pipermail/pgrouting-dev/2022-August/002311.html)

- What have I done this week?*
   * Updated the signature of all functions to output SQL Table rows instead of terminal messages. 
   * Completed Documentation for all OR-Tools functions. [Doc](https://manas23601.github.io/GSoC-pgRouting/dev/en/or_tools-category.html)
   * Updated `docqueries`, `pgTAPs` and `SQL` files for all OR-Tools functions.
   * Created documentation page for OR-Tools Category.
   * Created a Wiki page explaining the Pl/Python extension in vrpRouting. [PL/Python: What is it and how to use it](https://github.com/pgRouting/vrprouting/wiki/Pl-Python)
   * FOSS4G 2022 presentation.
   * Made a Pull Request with the following changes. ([Pull Request](https://github.com/pgRouting/GSoC-pgRouting/pull/257))

- What do I plan to do next week?*

   * Final PR to vrpRouting repo
   * Final report

- Am I blocked on anything?*
   * None

---
### Week 12 (August 29th - September 04th)

- Preparation of the final report

### Week 12 Report:

- Report Mail : [[SoC]](https://lists.osgeo.org/pipermail/soc/2022-September/004960.html), [[pgRouting-dev]](https://lists.osgeo.org/pipermail/pgrouting-dev/2022-September/002319.html)

---
# Log of Pull Requests

| Pull Request | Description | Date | Status |
| ------------ | ----------- | ---- | ------ |
| [#40](https://github.com/pgRouting/vrprouting/pull/40) |  [GSoC-2022] Experimental OR-Tools Category Bin Packing functions - vrp_knapsack, vrp_multiple_knapsack, vrp_bin_packing | September 5th, 2022 | Merged |
| [#257](https://github.com/pgRouting/GSoC-pgRouting/pull/257) |  GSoC-2022: Manas Sivakumar Week 11 | August 28th, 2022 | Merged |
| [#252](https://github.com/pgRouting/GSoC-pgRouting/pull/252) |  GSoC-2022: Manas Sivakumar Week 10 | August 21st, 2022 | Merged |
| [#247](https://github.com/pgRouting/GSoC-pgRouting/pull/247) |  GSoC-2022: Manas Sivakumar Week 8 | August 7th, 2022 | Merged |
| [#241](https://github.com/pgRouting/GSoC-pgRouting/pull/241) |  GSoC-2022: Manas Sivakumar Week 7 | July 31st, 2022 | Merged |
| [#236](https://github.com/pgRouting/GSoC-pgRouting/pull/236) |  GSoC-2022: Manas Sivakumar Week 6 | July 26th, 2022 | Merged |
| [#229](https://github.com/pgRouting/GSoC-pgRouting/pull/229) |  GSoC-2022: Manas Sivakumar Week 5 | July 18th, 2022 | Merged |
| [#227](https://github.com/pgRouting/GSoC-pgRouting/pull/227) |  GSoC-2022: Manas Sivakumar Week 4 | July 11th, 2022 | Merged |
| [#225](https://github.com/pgRouting/GSoC-pgRouting/pull/225) |  GSoC-2022: Manas Sivakumar Week 3 | July 3rd, 2022 | Merged |
| [#219](https://github.com/pgRouting/GSoC-pgRouting/pull/219) |  GSoC-2022: Manas Sivakumar Week 2 | June 26th, 2022 | Merged |
| [#215](https://github.com/pgRouting/GSoC-pgRouting/pull/215) |  GSoC-2022: Manas Sivakumar Week 1 | June 18th, 2022 | Merged |
| [#197](https://github.com/pgRouting/GSoC-pgRouting/pull/197) |  Task 2: Experience with GitHub & Git | February 11th, 2022 | GSoC Task Pull Request - Not to Merge |

# FOSS4G 2022 Presentation Slides
[GSoC_2022_ pgRouting_Presentation_Manas_Sivakumar](https://docs.google.com/presentation/d/1HbLVxSCwjrUiJE2cy3sdFihpyWihugJ02mJtr643B0Y/edit?usp=sharing)

# Final Report

(The below report was sent to the two mailing lists of OSGeo - [SoC](https://lists.osgeo.org/pipermail/soc/2022-September/004967.html) and [pgRouting-dev](https://lists.osgeo.org/pipermail/pgrouting-dev/2022-September/002324.html))

Hello Everyone,
    
With the Google Summer of Code 2022 coming to an end, I hereby present the final report of my work, which I have done over the course of this summer. Everything that has a beginning must have an end, it has been my pleasure working with the pgRouting community and mentors and becoming a part of OSGeo.

This report is in accordance with the guidelines set by [Google](https://developers.google.com/open-source/gsoc/help/work-product) and [OSGeo GSoC Admins](https://lists.osgeo.org/pipermail/soc/2022-September/004962.html).

1) - **Title**: Adding Google OR-Tools functionality to pgRouting
   - **Organisation**: pgRouting under OSGeo

2) **Abstract**:  The GSoC project dealt with the implementation of the [OR-Tools Bin Packing](https://developers.google.com/optimization/bin/bin) category functions in the vrpRouting repository of pgRouting.

Google OR-Tools is an open-source software suite that can solve optimization problems such as:
* Vehicle Routing
* Flows
* Integer and Linear Programming
* Constraint Programming
* Bin Packing  

The project dealt with implementing the OR-Tools Bin packing functionality as a PostgreSQL function so that it can be used directly in the database. It involved creating three functions in vrpRouting
- `vrp_knapsack`
- `vrp_multiple_knapsack`
- `vrp_bin_packing`  

3) **State of the Project Before GSoC**: Currently, in [vrpRouting](https://vrp.pgrouting.org/v0/en/introduction.html), Vehicle routing optimization functions with various constraints have been implemented and are in the experimental stage. No functions related to scheduling, linear optimization and bin packing have been implemented.

4) **The addition that my project brought to pgRouting:** 
My project added the code, documentation (with the docqueries), and the pgTAP tests of these three functions: 
- `vrp_knapsack`  
- `vrp_multiple_knapsack` 
- `vrp_bin_packing`  

These functions can now provide solutions to Bin Packing problems in vrpRouting.

5) **Potential Future Work**:  The library can be extended to solve other optimization problems like:  

* Vehicle Routing
* Scheduling
* Network Flows 

and also special functions (different signature but similar code) for different applications.

6) **Links**:
- **Tags**:
   - **OR-Tools Bin Packing** (2022-manas23601-ortools): https://github.com/pgRouting/GSoC-pgRouting/releases/tag/2022-manas23601-ortools
- **Pull Requests**:
   - **Final Pull Request**: Experimental OR-Tools Category Bin Packing functions: https://github.com/pgRouting/vrprouting/pull/40
   - **Intermediate Pull Request**: https://github.com/pgRouting/GSoC-pgRouting/pulls?q=is%3Apr+author%3Amanas23601+created%3A%3E2021-01-01+
- **Project Documentation**:
   - **Wiki Page**: GSoC 2022 Add Google OR Tools functionality in vrpRouting: https://github.com/pgRouting/pgrouting/wiki/GSoC-2022-Add-Google-OR-Tools-functionality-in-vrpRouting
   - **User's Documentation**: OR-Tools Category: https://manas23601.github.io/GSoC-pgRouting/dev/en/or_tools-category.html
   - **PL/Python What is it and How to use it?**: https://github.com/pgRouting/vrprouting/wiki/Pl-Python
- **Example Image**: https://drive.google.com/file/d/1pNO3h-zs4EHkwRvBhDrsM1SJZGaN6Oe2/view?usp=sharing
- **Media**:
   - **FOSS4G 2022 Presentation**: https://docs.google.com/presentation/d/1HbLVxSCwjrUiJE2cy3sdFihpyWihugJ02mJtr643B0Y/edit#slide=id.p1

7) **Blog**:  Work in Progress : https://manaspilot.blogspot.com/2022/08/google-summer-of-code.html  

I'm forever grateful for this opportunity. It has been a strange yet satisfying learning for me. I would be delighted if my code is useful to the community. Finally, thanks to my mentors Vicky and Ashish and all of you for your encouragement. Looking forward to contributing more and growing with the community.

Thanks and regards,  
Manas Sivakumar
# Community Bonding Period (May 20th - June 12th)

## Tasks

- [x] Request writing access to the OSGeo wiki, for editing all info related to my project.
- [x] Set up the development environment.
- [x] Interact with mentors, introduce myself to the community, and actively get involved in the discussion.
- [x] Set up a wiki page to keep track of weekly progress.
- [x] Add a wiki link to OSGeo's accepted student's wiki page.
- [x] Studied GSoC students guide and the OSGeo recommendations for students.
- [x] Introduce myself and my project on OSGeo's SOC and pgrouting-dev mailing list.
- [x] Get familiar with pgRouting’s development style. Understand expected coding, documentation, and testing standards set by pgRouting.
- [x] Develop a better understanding of PostgreSQL, PostGIS, Pl/pgSQL, and how they interact with pgRouting.
- [x] Learn to create unit tests using pgTAP.
- [X] Created a public repository [`GSoC-pgRouting`](https://github.com/Manas23601/GSoC-pgRouting) where all my works are reflected in the GSoC period.
- [x] Learned how and where to create Pull Request, merge and how to commit, etc.
- [x] Created a new branch named [`to be made`] in the GSoC-pgRouting repository, where I will be merging all the Pull Requests.

## Meeting Discussions

1. **June 3rd**
     - Introduction meeting with the mentors.
     - Basic Repository preparation of vrpRouting.
     - Understood the files and structures of functions.

2. **June 22nd**
     - Learned about code structures.
     - Learned about the work of different directories like src, sql, doc, docqueries, drivers and pgtaps.

3. **July 1st**
     - Review of the PR.
     - Learned how to add google OR-tools to CMakeLists.txt.
     - Learned how to make docqueries.

4. **July 6th**
     - Learned how to add example code in pgRouting.
     - Learned various developer techniques.

# Pre-Bonding Period (March 07th - April 19th)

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
- [PL/Python: What is it and how to use it](https://github.com/pgRouting/vrprouting/wiki/Pl-Python)
- [PL/Python — Python Procedural Language](https://www.postgresql.org/docs/current/plpython.html)