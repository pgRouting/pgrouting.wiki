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
      * [Week 1](#week-1)
      * [Week 2](#week-2)
      * [Week 3](#week-3)
      * [Week 4](#week-4)
      * [Week 5](#week-5)
      * [Week 6](#week-6)
      * [Week 7](#week-7)
      * [Week 8](#week-8)
      * [Week 9](#week-9)
      * [Week 10](#week-10)
      * [Week 11](#week-11)
      * [Week 12](#week-12)
   * [Log of Pull Requests](#log-of-pull-requests)
   * [Slides](#slides)
   * [Final Report](#final-report)
   * [References](#references)


# Proposal

### Brief Description

This project aims to implement Planar Face Extraction and K-Core Decomposition algorithms from the Boost Graph Library into pgRouting. These algorithms extend pgRouting’s capabilities in structural graph analysis.

Planar face extraction identifies the bounded regions (faces) formed by edges in a planar graph, which is useful for applications such as road network partitioning and spatial analysis. K-core decomposition assigns a core number to each vertex, representing its level of connectivity within the graph, and is widely used in network analysis and clustering.

By integrating these algorithms, pgRouting will support more advanced graph analysis directly within PostgreSQL, enabling efficient processing of large-scale geospatial and network data.

---

### State of the Project Before GSoC

Currently, pgRouting does not provide functions for planar face extraction or k-core decomposition. While planar face extraction  algorithms is available in the Boost Graph Library also k-core decomposition would be implemented from sctratch with standalone function, they have not yet been integrated into pgRouting.

This project will bridge that gap by implementing these algorithms within pgRouting’s existing architecture and exposing them through SQL interfaces.

---

### Deliverables

- Implementation of `pgr_planarFaces()` function.
- Implementation of `pgr_coreNumbers()` function.
- Integration with Boost Graph Library algorithms.
- SQL interface for both functions.
- User documentation for the new functions.
- pgTap test cases to ensure correctness and stability.
- A wiki page documenting weekly progress.
- Final and evaluation reports.

---

### Detailed Proposal

[Proposal link](https://drive.google.com/file/d/1mqDbU2YlvbKzPVllwwXmmE-YDX1BBUQE/view?usp=sharing)



Delivered:
Link to PR or to Tag based on the final status


</details>

## Participants

| Title             | GitHub Handle | Name            |
|------------------|--------------|-----------------|
| 1st Mentor       | [@cvvergara](https://github.com/cvvergara)   | Vicky Vergara     |
| 2nd Mentor       | [@robe2](https://github.com/robe2)| Regina Obe    |
| Student Developer| [@sakirr05](https://github.com/sakirr05)    | Md Sakir Ahmed  |

# Timeline & weekly report
Note: in reverse order: the most recent is first

## Second Coding Period

<details>
<summary> week 12 </summary>

### Week 12
Dates: (August 10 ~ August 16)

Proposed:
Final project polishing, retrospective cleanup, and post-review integration validation.


[Link to report mail](TBD)

</details>


<details>
<summary> week 11 </summary>

### Week 11
Dates: (August 3 ~ August 9)

Proposed:
Finalize merge-ready stabilization, rebasing, and review resolution.


[Link to report mail](TBD)

</details>


<details>
<summary> week 10 </summary>

### Week 10
Dates: (July 27 ~ August 2)

Proposed:
Perform large-scale validation and review-driven stabilization for both features.


[Link to report mail](TBD)

</details>


<details>
<summary> week 9 </summary>

### Week 9
Dates: (July 20 ~ July 26)

Proposed:
Complete documentation, validation, and integration cleanup for both algorithms.


[Link to report mail](TBD)

</details>


<details>
<summary> week 8 </summary>

### Week 8
Dates: (July 13 ~ July 19)

Proposed:
Stabilize `pgr_coreNumbers()` implementation with pgTap validation, benchmarks, and CI compatibility fixes.


[Link to report mail](TBD)

</details>


<details>
<summary> week 7 </summary>

### Week 7
Dates: (July 6 ~ July 12)

Proposed:
Integrate PostgreSQL wrappers and SQL result pipeline for `pgr_coreNumbers()`.


[Link to report mail](TBD)

</details>


## First Coding Period

<details>
<summary> week 6 </summary>

### Week 6
Dates: (June 29 ~ July 5)

Proposed:
Begin standalone `pgr_coreNumbers()` implementation using Batagelj–Zaversnik decomposition integrated with pgRouting graph structures.


[Link to report mail](TBD)

</details>


<details>
<summary> week 5 </summary>

### Week 5
Dates: (June 22 ~ June 28)

Proposed:
Finalize `pgr_planarFaces()` review-ready integration and begin `pgr_coreNumbers()` architecture preparation.


[Link to report mail](TBD)

</details>


<details>
<summary> week 4 </summary>

### Week 4
Dates: (June 15 ~ June 21)

Proposed:
Stabilize `pgr_planarFaces()` integration and complete validation/testing workflow.


[Link to report mail](TBD)

</details>


<details>
<summary> week 3 </summary>

### Week 3
Dates: (June 8 ~ June 14)

Proposed:
Begin PostgreSQL integration for `pgr_planarFaces()` with minimal wrapper and result pipeline support.


[Link to report mail](TBD)

</details>


<details>
<summary> week 2 </summary>

### Week 2
Dates: (June 1 ~ June 7)

Proposed:
Implement core planar face traversal logic and face recording workflow in isolated C++ prototypes.


[Link to report mail](TBD)

</details>


<details>
<summary> week 1 </summary>

### Week 1
Dates: (May 25 ~ May 31)

Proposed:
Study existing `pgr_isPlanar()` infrastructure and integrate Boyer–Myrvold embedding generation with reusable embedding storage for `pgr_planarFaces()`.


[Link to report mail](TBD)

</details>


## Community Bonding Period

<details>
<summary> Bonding period </summary>

> Goal: arrive at Week 1 with , proposal reviewed by mentors, study implementation of algorithms, and a clear understanding of pgRouting architecture.


### Week -3 (May 19 ~ May 24)

Proposed:
Study pgRouting architecture and refine implementation strategy after deeper analysis of planar traversal and k-core decomposition workflows.

Plan for the week:
- Research outer-face traversal handling and visitor traversal order
- Investigate standalone implementation strategy for `pgr_coreNumbers()`
- Study pgRouting SQL → C wrapper → C++ driver → Boost integration pipeline
- Research Batagelj–Zaversnik k-core decomposition workflow

Report:
- [x] Bonding period meeting
- [x] Prepared Wiki (copied from proposal)
- [x] Revised proposal timeline and implementation strategy
- [ ] Research about `planar_face_traversal` visitor workflow and outer-face handling
- [x] Investigated standalone `pgr_coreNumbers()` implementation feasibility
- [x] Studied pgRouting execution pipeline and Boost graph integration workflow
- [x] Researched Batagelj–Zaversnik degree-peeling decomposition process

[Link to report mail](TBD)


### Week -2 (May 11 ~ May 18)

Proposed:
Study planar face traversal behavior using Graphviz examples and Boost documentation. 

Plan for the week:
- Study `boyer_myrvold_planarity_test` embedding generation
- Experiment with Graphviz planar graph examples
- Research `planar_face_traversal` visitor workflow
- Study pgRouting SQL → C wrapper → C++ driver → Boost pipeline
- Revise implementation approach after architecture study

Report:

- [x] Studied Graphviz planar traversal examples
- [x] Researched `planar_face_traversal` workflow and visitor behavior
- [ ] Investigated outer-face traversal handling using Boost documentation and Graphviz experiments
- [x] Studied pgRouting execution pipeline (SQL → C wrapper → C++ driver → Boost)
- [x] Restructured proposal after deeper architecture study
- [x] Planned standalone `pgr_coreNumbers()` implementation approach
- [x] Researched core-number computation workflow and graph abstraction integration
- [x] Explored Boost Graph Library references related to k-core decomposition
- [x] Created discussion notes/questions regarding traversal behavior and implementation details



### Week -1 (May 1 ~ May 10)

Plan for the week:
- Bonding period meeting with mentors
- Prepare GSoC wiki structure from proposal
- Revise proposal after deeper algorithm research
- Research outer-face handling during planar traversal
- Study third algorithm/stretch-goal feasibility as homework

Report:

- [X] Bonding period meeting completed
- [X] GSoC wiki prepared from proposal
- [X] Proposal revision and implementation planning started
- [X] Outer-face traversal behavior researched
- [x] Third algorithm/stretch-goal research in progress

[Link to report mail](TBD)

</details>

# Log of Pull Requests

[Link to all the Pull Requests made in GSoC-pgRouting repository](https://github.com/pgRouting/GSoC-pgRouting/pulls?q=is%3Apr+author%3Akrashish8)

| Pull Request | Description | Date | Status |
| ------------ | ----------- | ---- | ------ |
| [# 1604](https://github.com/pgRouting/pgrouting/pull/) | TBD |TBD| TBD |
# Slides

TBD

# Final Report

TBD

6. **Links**:

(i) **Code Documentation**:

TBD

(ii) **Tags**:

TBD

(iii) **Pull Requests**:

TBD

(iv) **Wiki Pages**:

TBD

7. **Images**:

TBD

8. **Media**:

TBD


## 3. References

- pgRouting Documentation — https://docs.pgrouting.org/
- Diagram tools — Diagrams were created using Python (NetworkX + Matplotlib) and Draw.io
- Boost Graph Library — https://www.boost.org/doc/libs/release/libs/graph/
- Planar Face Traversal (Boost) —  
  https://www.boost.org/doc/libs/release/libs/graph/doc/planar_face_traversal.html
- Boyer-Myrvold Planarity Test (Boost) —  
  https://www.boost.org/doc/libs/release/libs/graph/doc/boyer_myrvold.html
- Batagelj, V. and Zaversnik, M.  
  *An O(m) Algorithm for Cores Decomposition of Networks.*  
  arXiv:cs/0310049, 2003.
- OSGeo GSoC Guidelines —  
  https://wiki.osgeo.org/wiki/Google_Summer_of_Code
