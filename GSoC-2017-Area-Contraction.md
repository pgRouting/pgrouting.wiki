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
 * [References](#references)
 * [Weekly Reports](#weekly-reports)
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


# Brief Idea of Area Contraction

Area contraction refers to contracting the graph of an area (defined by a set of border vertices and edges connecting the border vertices) taking only the shortest paths between each border vertex, keeping the border vertices prohibited from contraction.

# State of Project Before GSoC 2017

Before GSoc 2017, Mr. Sankepally Rohith Reddy added a contraction framework to pgRouting along with dead contraction and linear contraction algorithms. The framework supports addition of new contraction algorithms to pgRouting. This work was undertaken as GSoC 2016 work for pgRouting. Details of his work can be found in his [wiki](https://github.com/pgRouting/pgrouting/wiki/GSoC-2016-Contraction#report-13).

# Additions Proposed in GSoc 2017

I propose to implement the area contraction algorithm in this GSoC. The detailed approach can be found in the proposal. The proposed additions are:

 - Implementation of a function Area Contraction
 - This implementation shall have the following characteristics:
   - The user will be able to select the border vertices of an area
   - Number of overlapping sub-paths will also be provided as output

# Project

 - [Proposal](https://drive.google.com/open?id=0Bwu9ahpsJNG3WGlXQ0dlSVRTSjQ)
 - [Slides for Example of Area Contraction]()

# My Contributions

 - Project Branch    - https://github.com/pgRouting/pgrouting/tree/gsoc/areaContraction
 - My pgRouting fork - https://github.com/daas-ankur-shukla/pgrouting
 - My Pull Requests  - https://github.com/pgRouting/pgrouting/pulls/daas-ankur-shukla

# Biography

 - **Name**   : Ankur Shukla
 - **Country**: India
 - **School** : Indian Institute of Technology, Bombay
   - **Department**: [Centre of Studies in Resources Engineering](http://www.csre.iitb.ac.in/)
 - **Degree** : 
   - **Bachelors** : *Electrical Engineering*
   - **Masters**   : *Geoinformatics and Natural Resources Engineering*
 - **Contacts** : 
   - **Email**     : work.ankurshukla@gmail.com
   - **Linkedin**  : [Profile](https://www.linkedin.com/in/ankur-shukla-8b73b266/)
 
# References

 1. CppCon 2015: Michael VanLoon [“STL Algorithms in Action”](https://www.youtube.com/watch?v=eidEEmGLQcU)
 2. Code Linting [C++ Coding Style Guide](https://google.github.io/styleguide/cppguide.html)
 3. [PgRouting Developer's Documentation](http://docs.pgrouting.org/doxy/2.5/index.html)



# Weekly Reports

 ## Week 12

 ## Week 11

 ## Week 10

 ## Week 9

 ## Week 8

 ## Week 7

 ## Week 6

 ## Week 5

 ## Week 4

 ## Week 3

 ## Week 2

 ## Week 1














