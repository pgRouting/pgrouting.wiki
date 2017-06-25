# Contents of the Wiki
 * [Brief Idea of Area Contraction](#brief-idea-of-area-contraction)
 * [State of Project Before GSoC 2017](#state-of-project-before-gsoc-2017)
 * [Additions Proposed in GSoc 2017](#additions-proposed-in-gsoc-2017)
 * [Project](#project)
   * Proposal
   * Slides
 * [My Contributions](#my-contributions)
   * Project Branch
   * My pgRouting fork
   * My Pull Requests
 * [Biography](#biography)
 * [Meetings](#meetings)
 * [References](#references)
 * [Weekly Consolidated Reports](#weekly-consolidated-reports)
   * [Week 12](#week-12)
   * [Week 11](#week-11)
   * [Week 10](#week-10)
   * [Week 9](#week-9)
   * [Week 8](#week-8)
   * [Week 7](#week-7)
   * [Week 6](#week-6)
   * [Week 5](#week-5)
   * [Week 4](#week-4)
   * [Week 3](#week-3)
   * [Week 2](#week-2)
   * [Week 1](#week-1)
 * [Weekly Tasks](#weekly-tasks)
   * [Week 12 Tasks](#week-12-tasks)
   * [Week 11 Tasks](#week-11-tasks)
   * [Week 10 Tasks](#week-10-tasks)
   * [Week 9 Tasks](#week-9-tasks)
   * [Week 8 Tasks](#week-8-tasks)
   * [Week 7 Tasks](#week-7-tasks)
   * [Week 6 Tasks](#week-6-tasks)
   * [Week 5 Tasks](#week-5-tasks)
   * [Week 4 Tasks](#week-4-tasks)
   * [Week 3 Tasks](#week-3-tasks)
   * [Week 2 Tasks](#week-2-tasks)
   * [Week 1 Tasks](#week-1-tasks)
   * [Community Bonding Period](#community-bonding-period)
   * [Pre-Community Bonding Period](#pre-community-bonding-period)
   * [Acquaintance with pgRouting and the Community](#acquaintance-with-pgrouting-and-the-community)


# Brief Idea of Area Contraction

Area contraction refers to contracting the graph of an area (defined by a set of border vertices and edges connecting the border vertices) taking only the shortest paths between each border vertex, keeping the border vertices prohibited from contraction.

# State of Project Before GSoC 2017

Before GSoc 2017, [Mr. Sankepally Rohith Reddy](https://github.com/sankepallyrohithreddy) added a contraction framework to pgRouting along with dead contraction and linear contraction algorithms. The framework supports addition of new contraction algorithms to pgRouting. This work was undertaken as GSoC 2016 work for pgRouting. Details of his work can be found in his [Wiki](https://github.com/pgRouting/pgrouting/wiki/GSoC-2016-Contraction).

# Additions Proposed in GSoc 2017

I propose to implement the area contraction algorithm in this GSoC. The detailed approach can be found in the proposal. The proposed additions are:

 - Implementation of a function Area Contraction
 - This implementation shall have the following characteristics:
   - The user will be able to select the border vertices of an area
   - Number of overlapping sub-paths will also be provided as output

# Project

 - [Proposal](https://drive.google.com/open?id=0Bwu9ahpsJNG3WGlXQ0dlSVRTSjQ)

# My Contributions

 - Project Branch    - [gsoc/areaContraction](https://github.com/pgRouting/pgrouting/tree/gsoc/areaContraction)
 - My pgRouting fork - [daas-ankur-shukla/pgrouting](https://github.com/daas-ankur-shukla/pgrouting)
 - My Pull Requests  - [All PRs to pgRouting main repo](https://github.com/pgRouting/pgrouting/pulls?utf8=✓&q=is%3Apr%20author%3Adaas-ankur-shukla%20)
   - [#854](https://github.com/pgRouting/pgrouting/pull/854)
   - [#852](https://github.com/pgRouting/pgrouting/pull/852)
   - [#851](https://github.com/pgRouting/pgrouting/pull/851)
   - [#850](https://github.com/pgRouting/pgrouting/pull/850)
   - [#828](https://github.com/pgRouting/pgrouting/pull/828)
   - [#820](https://github.com/pgRouting/pgrouting/pull/820)
   - [#817](https://github.com/pgRouting/pgrouting/pull/817)
   - [#816](https://github.com/pgRouting/pgrouting/pull/816)
   - [#810](https://github.com/pgRouting/pgrouting/pull/810)
   - [#808](https://github.com/pgRouting/pgrouting/pull/808)
   - [#807](https://github.com/pgRouting/pgrouting/pull/807)
   - [#803](https://github.com/pgRouting/pgrouting/pull/803)
   - [#793](https://github.com/pgRouting/pgrouting/pull/793)
   - [#789](https://github.com/pgRouting/pgrouting/pull/789)
   - [#744](https://github.com/pgRouting/pgrouting/pull/744)
   - [#743](https://github.com/pgRouting/pgrouting/pull/743)
   - [#738](https://github.com/pgRouting/pgrouting/pull/738)
   - [#735](https://github.com/pgRouting/pgrouting/pull/735)

# Biography

 - **Name**   : Ankur Shukla
 - **Country**: India
 - **Schools & Degrees** : 
   - **Masters**   : *Geoinformatics and Natural Resources Engineering*
     - **School**    : [Indian Institute of Technology, Bombay](http://iitb.ac.in/)
     - **Department**: [Centre of Studies in Resources Engineering](http://www.csre.iitb.ac.in/)
   - **Bachelors** : *Electrical Engineering*
     - **School**    : [Kamla Nehru Institute of Technology, Sultanpur](http://knit.ac.in/)
     - **Department**: Department of Electrical Engineering
 - **Contacts** : 
   - **Email**     : work.ankurshukla@gmail.com
   - **Linkedin**  : [Profile](https://www.linkedin.com/in/ankur-shukla-8b73b266/)

# Meetings

The following issues contain the gist of my meetings with my mentors and fellow GSoC students. The meetings have been in the form of [gitter chats](https://gitter.im/pgRouting/pgrouting/archives/all) as well as chats on google hangouts. These meetings have served as concepts building sessions, doubt clearing sessions and most importantly bonding sessions for the community: [Meeting Issues](https://github.com/daas-ankur-shukla/pgrouting/issues?utf8=%E2%9C%93&q=is%3Aissue%20label%3AMeeting%20)
- [June 22](https://github.com/daas-ankur-shukla/pgrouting/issues/37) - Graphs, Vertices and Edges in pgRouting
- [June 21](https://github.com/daas-ankur-shukla/pgrouting/issues/38) - Psuedo Code for Area Contraction
- [June 13](https://github.com/daas-ankur-shukla/pgrouting/issues/31) - No Circular Merges
- [June 9 & 12](https://github.com/daas-ankur-shukla/pgrouting/issues/33) - Preparing Tests & Documentation
- [June 7](https://github.com/daas-ankur-shukla/pgrouting/issues/29) - contractGraph.c file Code
- [June 6](https://github.com/daas-ankur-shukla/pgrouting/issues/27) - Issues
- [June 3](https://github.com/daas-ankur-shukla/pgrouting/issues/24) - Code Structure
- [June 2](https://github.com/daas-ankur-shukla/pgrouting/issues/23) - New Documentation Structure Discussion
- [June 1](https://github.com/daas-ankur-shukla/pgrouting/issues/22) -  Implement Changes in Template Code and Standardize Array Variable Names
- [May 31](https://github.com/daas-ankur-shukla/pgrouting/issues/20) - About flow of control in pgRouting
- [May 30](https://github.com/daas-ankur-shukla/pgrouting/issues/21) - Discussion on pgr_areaContraction
- [May 28](https://github.com/daas-ankur-shukla/pgrouting/issues/15) - Creating PR when in Doubt
- [May 26](https://github.com/daas-ankur-shukla/pgrouting/issues/13) - Keeping Upto Date
 
# References

 1. CppCon 2015: Michael VanLoon [“STL Algorithms in Action”](https://www.youtube.com/watch?v=eidEEmGLQcU)
 2. Code Linting [C++ Coding Style Guide](https://google.github.io/styleguide/cppguide.html)
 3. [PgRouting Developer's Documentation](http://docs.pgrouting.org/doxy/2.5/index.html)
 4. [CPPReference](http://en.cppreference.com/w/)

# Weekly Consolidated Reports

## Week 12

 ## Week 11

 ## Week 10

 ## Week 9

 ## Week 8

 ## Week 7

 ## Week 6

 ## Week 5

 ## Week 4
       June 20 - June 26
   - **What did I plan to achieve this week?**
     - Finish coding `pgr_areaContraction`
     - Write tests for function logic
     - Finish documentation for `pgr_areaContraction`
     - Finish proposal documentation
     - Prepare work for Phase 1 submission 
   - **What did I achieve this week?**
     - Added code for calling many many Dijkstra function -> [Commit To #852](https://github.com/pgRouting/pgrouting/pull/852/commits/f4d20da86bd05b4ae19c511a967d84b83a40bfad) & [Commit To #852](https://github.com/pgRouting/pgrouting/pull/852/commits/213dce60f94c58e269e5818ec7b434639ca42913)
     - Added code for handling duplicate values in border vertices input -> [Commit To #852](https://github.com/pgRouting/pgrouting/pull/852/commits/77d46f4b5db5491e2ac7f7f1687f8396fb13b0a5)
     - Added proof of concept 1 -> [Commit To #852](https://github.com/pgRouting/pgrouting/pull/852/commits/990eff1836979a78633e641514f4ae51a4c0a2e8)
   - **What do I plan to do next week?**
     - Finish coding `pgr_areaContraction` logic
     - Write tests for function logic
     - Finish documentation for `pgr_areaContraction`
     - Finish proposal documentation
     - Prepare work for Phase 1 submission 
   - **Impediments?**
     - No impediments this week

 ## Week 3
       June 13 - June 19
   - **What did I plan to achieve this week?**
     - Learn to use tests in pgRouting
     - Use pgTap to create unit tests for pgr_areaContraction 
     - Generate documentation tests
   - **What did I achieve this week?**
     - [x] Added Skeleton Code for pgr_areaContraction logic -> [Issue #35](https://github.com/daas-ankur-shukla/pgrouting/issues/35) & [PR #852](https://github.com/pgRouting/pgrouting/pull/852)
     - [x] Started with Proposal Documentation -> [Issue #32](https://github.com/daas-ankur-shukla/pgrouting/issues/32) & [PR #854](https://github.com/pgRouting/pgrouting/pull/854)
     - [x] Prepared documentation for pgr_areaContraction signature -> [Issue #32](https://github.com/daas-ankur-shukla/pgrouting/issues/32) & [PR #850](https://github.com/pgRouting/pgrouting/pull/850), [#851](https://github.com/pgRouting/pgrouting/pull/851) & [#852](https://github.com/pgRouting/pgrouting/pull/852)
     - [x] Generated tests for pgr_areaContraction by modifying the template test -> [Issue #34](https://github.com/daas-ankur-shukla/pgrouting/issues/34) & [PR #828](https://github.com/pgRouting/pgrouting/pull/828)
   - **What do I plan to do next week?**
     - Finish coding `pgr_areaContraction`
     - Write tests for function logic
     - Finish documentation for `pgr_areaContraction`
     - Finish proposal documentation
     - Prepare work for Phase 1 submission 
   - **Impediments?**
     - No impediments this week.

 ## Week 2
       June 6 - June 12
   - **What did I plan to do this week?**
     - Study the signature of [pgr_contractGraph](http://docs.pgrouting.org/2.4/en/pgr_contractGraph.html) designed by Rohith
     - Work on output parameters of pgr_areaContraction
     - Learn to use tests in pgRouting (pgTap)
     - Use pgTap to create unit tests for pgr_areaContraction 
     - Generate documentation tests
     - Prepare a brief write up about my conclusions for my comparisons between the signatures of pgr_contractGraph and pgr_dijkstra and study of pgr_contractGraph
     - Complete remaining C++ videos
   - **What did I achieve this week?**
     - [x] Made changes to areaContraction_driver.cpp file to fix Travis warning, change to C++ structures -> [Issue #30](https://github.com/daas-ankur-shukla/pgrouting/issues/30) & [PR #820](https://github.com/pgRouting/pgrouting/pull/820), [PR #816](https://github.com/pgRouting/pgrouting/pull/816)
     - [x] Watched C++ videos -> [Issue #2](https://github.com/daas-ankur-shukla/pgrouting/issues/2)
     - [x] Fixed a petite bug in contractGraph.c -> [PR #817](https://github.com/pgRouting/pgrouting/pull/817)
     - [x] Learned about contractGraph.c code -> [Issue #29](https://github.com/daas-ankur-shukla/pgrouting/issues/29)
     - [x] Fitted areaContraction to contract_rt by modifying output parameters and C code -> [Issue #28](https://github.com/daas-ankur-shukla/pgrouting/issues/28) & [PR #816](https://github.com/pgRouting/pgrouting/pull/816)
     - [x] Updated my fork and clone with latest documentation structure changes in develop branch. Moved documentation files in areaContraction directory to get in sync in with the new structure -> [Issue #26](https://github.com/daas-ankur-shukla/pgrouting/issues/26) & [PR #810](https://github.com/pgRouting/pgrouting/issues/810)
     - [x] Started discussion on Contraction code. Opened an issue for Q & A on the code for doubt resolution -> Issue [#25](https://github.com/daas-ankur-shukla/pgrouting/issues/25)
   - **What do I plan to do next week?**
     - Learn to use tests in pgRouting (pgTap)
     - Use pgTap to create unit tests for pgr_areaContraction 
     - Generate documentation tests
   - **Impediments?**
     - No impediments this week.

 ## Week 1
       May 30 - June 4
   - **What did I plan to do this week?**
     - Understand the flow of control in pgRouting code for a new function
     - Compare the signatures of [pgr_contractGraph](http://docs.pgrouting.org/2.4/en/pgr_contractGraph.html) and [pgr_dijkstra_many_to_many](http://docs.pgrouting.org/2.4/en/pgr_dijkstra.html#pgr-dijkstra-many-to-many)
     - Draw conclusions weather the difference is trivial or not, based on the comparison
     - Design signature for pgr_areaContraction
     - Create template code for pgr_areaContraction from create.sh script
     - Modify the template code for pgr_areaContraction to suit the new signature
     - Fix Travis and Appveyor warnings
     - Create relevant issues for tasks and meetings
   - **What did I achieve this week?**
     - [x] Understood the flow of control of code by extensive discussion on the topic with my mentors
           - Created relevant issues with notes of the discussion. They can come handy for me and others -> [Issue #20](https://github.com/daas-ankur-shukla/pgrouting/issues/20) & [Issue #24](https://github.com/daas-ankur-shukla/pgrouting/issues/24)
     - [x] Compared the signatures of pgr_contractGraph and pgr_dijkstra
     - [x] Designed the input signature of pgr_areaContraction -> `pgr_areaContraction(sql, borderVerticesArray)`
     - [x] Created template code for pgr_areaContraction using that of pgr_dijkstra by modifying create.sh script -> [Issue #19](https://github.com/daas-ankur-shukla/pgrouting/issues/19) & [Issue #21](https://github.com/daas-ankur-shukla/pgrouting/issues/21)
     - [x] Modified the template code for pgr_areaContraction to suit the new signature -> [Issue #22](https://github.com/daas-ankur-shukla/pgrouting/issues/22)
     - [x] Implemented new standard of array names in template code
     - [x] Fixed Travis and Appveyor warnings by removing tests from `tests.conf` file
     - [x] Created relevant issues for tasks and meetings
   - **What do I plan to do next week?**
     - Study the signature of [pgr_contractGraph](http://docs.pgrouting.org/2.4/en/pgr_contractGraph.html) designed by Rohith
     - Work on output parameters of pgr_areaContraction
     - Learn to use tests in pgRouting (pgTap)
     - Use pgTap to create unit tests for pgr_areaContraction 
     - Generate documentation tests
     - Complete remaining C++ videos
   - **Impediments?**
     - Initially I was confused regarding the flow of control. But now I have gained clarity on the same.
     - My less knowledge about the STL and C++ is slowing me down. I plan to overcome this in the coming week.

# Weekly Tasks

 ## Week 12 Tasks

 ## Week 11 Tasks

 ## Week 10 Tasks

 ## Week 9 Tasks

 ## Week 8 Tasks

 ## Week 7 Tasks

 ## Week 6 Tasks

 ## Week 5 Tasks

 ## Week 4 Tasks
   - **(20 June-26 June)**
     - Added code to pgr_areaContraction code
       - [Issue #35](https://github.com/daas-ankur-shukla/pgrouting/issues/35)
         - [x] Added code for calling Many Many Dijkstra
         - [x] Added code for handling duplicate values in border vertices input
         - [x] Started with Proof of Concept 1 Documentation
       - Solved by adding commits to [PR #852](https://github.com/pgRouting/pgrouting/pull/852)

 ## Week 3 Tasks
   - **(13 June-19 June)**
     - Skeleton Code in pgr_areaContract.hpp
       - [Issue #35](https://github.com/daas-ankur-shukla/pgrouting/issues/35)
         - [x] Create `pgr_areaContract.hpp` file
         - [x] Add skeletal code to `pgr_areaContract.hpp`
         - [x] Add `pgr_areaContraction.hpp`
         - [x] Define template class and functions for areaContraction logic
       - Solving in [PR #852](https://github.com/pgRouting/pgrouting/pull/852)
     - Proposal Documentation
       - [Issue #32](https://github.com/daas-ankur-shukla/pgrouting/issues/32)
         - [x] Add proposal documentation file `areaContraction.rst`
         - [x] Add proposal documentation images
       - Solving in [PR #854](https://github.com/pgRouting/pgrouting/pull/854)
     - Documentation for pgr_areaContraction
       - [Issue #32](https://github.com/daas-ankur-shukla/pgrouting/issues/32)
         - [x] Change the pgr_areaContraction.rst to correct areaContraction documentation
       - Solved in [PR #850](https://github.com/pgRouting/pgrouting/pull/850), [#851](https://github.com/pgRouting/pgrouting/pull/851) & [#852](https://github.com/pgRouting/pgrouting/pull/852)
     - Tests for pgr_areaContraction
       - [Issue #34](https://github.com/daas-ankur-shukla/pgrouting/issues/34)
         - [x] Modify the signature of the existing template test for pgr_areaContraction
       - Solved in [PR #828](https://github.com/pgRouting/pgrouting/pull/828) 

 ## Week 2 Tasks
   - **(6 June-12 June)**
     - Adapt areaContraction_driver.cpp code according to contractGraph_driver.cpp
       - Analyse the code in [contractGraph_driver.cpp](https://github.com/daas-ankur-shukla/pgrouting/blob/gsoc/areaContraction/src/contraction/src/contractGraph_driver.cpp) file and adapt areaContraction_driver.cpp file 
         - [x] Remove code which is not required
         - [x] Add required header files
         - [x] Remove input parameters which are not required
         - [x] Convert to C++ structures
       - Solved in [PR #820](https://github.com/pgRouting/pgrouting/pull/820) & [PR #816](https://github.com/pgRouting/pgrouting/pull/816)
     - Solved a petite bug in contractGraph.c
       - Solved in [PR #817](https://github.com/pgRouting/pgrouting/pull/817)
     - Watched C++ for improving language understanding
       - [x] https://www.youtube.com/watch?v=eidEEmGLQcU
       - [x] https://www.youtube.com/watch?v=u5senBJUkPc
       - [x] https://www.youtube.com/watch?v=YnWhqhNdYyk
       - [x] https://www.youtube.com/watch?v=1OEu9C51K2A
       - [x] https://www.youtube.com/watch?v=xnqTKD8uD64
       - [x] https://www.youtube.com/watch?v=86xWVb4XIyE
     - Fitting pgr_areaContraction to the output of contract_rt
       - [Issue #28](https://github.com/daas-ankur-shukla/pgrouting/issues/28)
         - Edit the areaContraction.sql file 
         - Edit areaContraction.c file
       - [Issue #22](https://github.com/daas-ankur-shukla/pgrouting/issues/22)
         - Change General_path_t structure to contract_rt
       - Solved in [PR #816](https://github.com/pgRouting/pgrouting/pull/816)
     - Move files around
       - [Issue #26](https://github.com/daas-ankur-shukla/pgrouting/issues/26)
         - Create new branch from gsoc/areaContraction
         - Fetch upstream changes and merge to the new branch
         - Create the directory `areaContraction` inside doc directory
         - Move documentation to new directory -> `git mv src/areaContraction/doc/*   doc/areaContraction`
         - Move query files to the doc/queries directory -> `git mv doc/areaContraction/*.queries doc/queries`
         - Edit doc/queries/CMakeLists.txt to include `doc-pgr_areaContraction.queries`
         - Create CMakeLists.txt in doc/areaContraction -> `cp doc/allpairs/CMakeLists.txt doc/areaContraction`
         - Edit the new CMakeLists.txt file to include areaContraction documentation file `pgr_areaContraction.rst`
         - Uncomment the areaContraction line new configuration.conf file 
         - Commit and Push
         - Merge in gsoc/areaContraction
       - Solved by [PR #810](https://github.com/pgRouting/pgrouting/pull/810)
 ## Week 1 Tasks
   - **(30 May-5 June)**
     - Fix Travis and Appveyor Warnings by modifying the code
       - [Issue #22](https://github.com/daas-ankur-shukla/pgrouting/issues/22)
       - [Issue #21](https://github.com/daas-ankur-shukla/pgrouting/issues/21)
       - Fixed by [PR #807](https://github.com/pgRouting/pgrouting/pull/807) & [PR #808](https://github.com/pgRouting/pgrouting/pull/808)
     - Modify areaContraction file according to the new naming standard for array and array size variables
       - Vicky Vergara's Fork [Issue #150](https://github.com/cvvergara/pgrouting/issues/150)
       - [x] Modify the files according to the new standard
     - Learn about the flow of control in pgRouting via template excercise
       - [Issue #20](https://github.com/daas-ankur-shukla/pgrouting/issues/20)
     - Create a sample database with pgRouting sample data
       - [Sampledata](http://docs.pgrouting.org/latest/en/sampledata.html)
       - [Issue #16](https://github.com/daas-ankur-shukla/pgrouting/issues/16)
     - Create template function for pgr_areaContraction
       - [Issue #19](https://github.com/daas-ankur-shukla/pgrouting/issues/19)
         - Modify generated template files to suit the needs of the desired function
           - [x] Modify `sql\areaContraction\areaContraction.sql` file 
           - [x] Modify `src\areaContraction\src\areaContraction.c` file
           - [x] Modify `drivers\areaContraction\areaContraction_driver.h` file
           - [x] Modify `src\areaContraction\src\areaContraction_driver.cpp` file
         - Make a copy of create.sh as `mycreate.sh`
         - Change the new script to suit the function signature desired for pgr_areaContraction
         - Generate new function directories using the modified script
       - Solving by [PR #151](https://github.com/cvvergara/pgrouting/pull/151)  

 ## Community Bonding Period
   - **Week D (25-29 May)**
     - Fix PostGIS installation on Appveyor for gsoc/areaContraction branch
       - [Issue #14](https://github.com/daas-ankur-shukla/pgrouting/issues/14)
         - Appveyor: Changed PG_VERSION to 2.3.2 in the build because 2.3.1 is no longer available
         - Updated to latest changes on develop
       - Solved in [PR #803](https://github.com/pgRouting/pgrouting/pull/803)
     - Publish GSoC branches and make gsoc/areaContraction as default
       - [x] Publish a the GSoC branches on my fork
       - [x] Make gsoc/areaContraction my default branch 
     - Deleting Stale Branches from Clone and Fork
       - [x] fix/forloops
       - [x] gsocprac2
       - [x] practice/mydijkstra
       - [x] fixes
       - [Issue #12](https://github.com/daas-ankur-shukla/pgrouting/issues/12)
         - [x] Read http://railsware.com/blog/2014/08/11/git-housekeeping-tutorial-clean-up-outdated-branches-in-local-and-remote-repositories/
     - Keeping Up to Date with the Latest Changes
       - [Issue #13](https://github.com/daas-ankur-shukla/pgrouting/issues/13)
         - git fetch upstream
         - git checkout branch
         - git merge upstream/branch
   - **Week C (18-24 May)**
     - Updated my [Wiki](https://github.com/pgRouting/pgrouting/wiki/GSoC-2017-Area-Contraction)
     - Create a new function pgr_ankurDijkstra as team work practice task
       - [Issue #18](https://github.com/daas-ankur-shukla/pgrouting/issues/18)
         - Make a copy of create.sh as mycreate.sh
         - Execute mycreate.sh to create function directories - src/ankurDijkstra
         - Change template code to match new function code
         - Add pgr_ankurDijkstra to CmakeLists.txt
         - Fix pgTap tests
         - Fix Appveyor build fail
         - Make a pull request to cvvergara' [fork](https://github.com/cvvergara/pgrouting)
       - Solved in [PR #138](https://github.com/cvvergara/pgrouting/pull/138)
     - Special Task
       - [Issue #11](https://github.com/daas-ankur-shukla/pgrouting/issues/11)
         - Change pgr_contracted_blob to Contracted_rt
       - Solved by adding [commit](https://github.com/pgRouting/pgrouting/pull/793/commits/431c326d0ff6ab3e991285e7fb9bca3c163117b7) to [PR #783](https://github.com/pgRouting/pgrouting/pull/793)
     - Create a new structure
       - [Issue #10](https://github.com/daas-ankur-shukla/pgrouting/issues/10)
         - Create the include/c_types/pgr_contracted_blob.h using `create.sh`
         - Copy pgr_contracted_blob structure from pgr_types.h to the new file
         - Code passed locally
         - Lint the header
         - sh tools/scripts/code_checker.sh h
         - Make PR
       - Solved in [PR #783](https://github.com/pgRouting/pgrouting/pull/793)
   - **Week B (11-17 May)**
     - Practice Code Linting
       - [Issue #8](https://github.com/daas-ankur-shukla/pgrouting/issues/8) derived from [instructions](https://github.com/cvvergara/pgrouting/issues/132)
         - Lint `src/trsp/src/trsp_driver.h`
         - Create PR
       - Solved in [PR #789](https://github.com/pgRouting/pgrouting/pull/789)
     - Update [OSGeo GSoC](https://wiki.osgeo.org/wiki/Google_Summer_of_Code_2017_Accepted)
       - [x] Create OSGeo Login
       - [x] Update Wiki and Github Repo details on OSGeo GSoC page
     - Learn about current organization pgRouting
     - An Experiment
       - [x] Update fork
       - [x] Compile locally
       - [x] Time local compilation
   - **Week A (4-10 May)**
     - [x] Add issues to milestones
     - [x] Create Milestones on my fork 
       - [My Milestones](https://github.com/daas-ankur-shukla/pgrouting/milestones) 
     - [x] Get added to [pgRouting](https://github.com/pgRouting) on Github
     - [x] Get acquainted with other GSoC wikis
     - [x] Set up Wiki at main repo
     - [x] Proposal Accepted

 ## Pre-Community Bonding Period
  
   - Prepare and Improve Proposal
     - [x] Share a draft with the community
     - [x] Follow OSGeo template
     - [x] Consider timeline, improve plan
     - [x] Prepare example demo of area contraction using pgRouting sample data
       - [Issue #7](https://github.com/daas-ankur-shukla/pgrouting/issues/7)
     - [x] Integrate demo in proposal
     - [x] Finalize proposal
   - Rectify Warning Messages for Travis Tests
     - [Issue #4](https://github.com/daas-ankur-shukla/pgrouting/issues/4)
     - Solved in [PR #743](https://github.com/pgRouting/pgrouting/pull/743)
   - Develop familiarity with git branching model and commands
     - [Issue #6](https://github.com/daas-ankur-shukla/pgrouting/issues/6)
       - http://nvie.com/posts/a-successful-git-branching-model/
       - https://git-scm.com/doc
   - Develop familiarity with instructions for students and start with project proposal
     - [Issue #3](https://github.com/daas-ankur-shukla/pgrouting/issues/3)
       - Read GSoc Student Manual
       - Read FLOSS Manual for students
       - Read OSGeo Manual for students
       - Post proposal link
   - Get Familiar with C++
     - [Issue #2](https://github.com/daas-ankur-shukla/pgrouting/issues/2)
       - Watch C++ and STL Videos
         - [x] https://www.youtube.com/watch?v=Vc1RyqWFbiA&list=PL5jc9xFGsL8G3y3ywuFSvOuNm3GjBwdkb&index=1
         - [x] https://www.youtube.com/watch?v=ltBdTiRgSaw&list=PL5jc9xFGsL8G3y3ywuFSvOuNm3GjBwdkb&index=2
         - [x] https://www.youtube.com/watch?v=gxZJ5JNuWMY&list=PL5jc9xFGsL8G3y3ywuFSvOuNm3GjBwdkb&index=3
   - Get familiar with pgRouting
     - [Issue #1](https://github.com/daas-ankur-shukla/pgrouting/issues/1)
       - Start on develop branch
       - Choose a compilation warning on a file that belongs to pgRouting
       - Propose a solution to remove the warning
       - Submit a pull request to develop.
   - Create Travis and Appveyor accounts
       - [x] [Travis](https://travis-ci.org/profile/daas-ankur-shukla)
       - [x] [Appveyor](https://ci.appveyor.com/project/daas-ankur-shukla/pgrouting)

 ## Acquaintance with pgRouting and the Community

   - [x] Make starting issues on my fork
   - [x] Enable Issues on fork
   - [x] Fork pgRouting
   - [x] Compile pgRouting
   - [x] Install pgRouting Dependencies 
     - [x] cmake     -    3.5.1
     - [x] C++ compiler    -    5.4.0
     - [x] postgreSQL    -    9.5
     - [x] postGIS    -    2.2
     - [x] Boost graph library    -    1.58
     - [x] CGAL    -    4.7-4
     - [x] perl    -    5.22.1-9
     - [x] pgtap    -    3.31-2
   - [x] Install Ubuntu 16.04 LTS Desktop
   - [x] Introduce yourself
   - [x] Approach the community 