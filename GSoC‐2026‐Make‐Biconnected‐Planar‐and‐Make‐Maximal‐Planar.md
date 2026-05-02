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

## Brief Description
This project completes pgRouting's planar graph pipeline by implementing two missing 
Boost Graph Library algorithms:

- **pgr_makeBiconnectedPlanar** — adds the minimum set of edges to a connected planar 
graph to eliminate all articulation points, producing a biconnected graph while preserving planarity.

- **pgr_makeMaximalPlanar** — triangulates a biconnected planar graph by adding edges 
until every face is a triangle, reaching the maximum edge count E = 3V − 6 permitted by Euler's formula.

Together with the existing pgr_makeConnected, these form a complete pipeline:
pgr_makeConnected → pgr_makeBiconnectedPlanar → pgr_makeMaximalPlanar

This pipeline unlocks downstream Boost layout algorithms (chrobak_payne_straight_line_drawing, 
planar_canonical_ordering) that are currently inaccessible to pgRouting users.

Estimated size: ~350 hours (Large project)

Stretch goal (if time permits): pgr_findOddCycle — returns the exact vertex sequence of 
the odd cycle that certifies non-bipartiteness, as a diagnostic complement to pgr_bipartite.

TBD based on your proposal

## State of the Project Before GSoC
pgRouting already provides partial support for planar graph preprocessing:

- pgr_makeConnected (Step 1 of the planar pipeline) — exists
- pgr_isPlanar / pgr_boyerMyrvold (planarity testing) — exists
- pgr_bipartite (2-coloring) — exists

Three concrete gaps remain:

1. No biconnection for planar graphs — after pgr_makeConnected, there is no function 
   to eliminate articulation points while preserving planarity.

2. No triangulation — a biconnected planar graph cannot be triangulated within pgRouting, 
   making chrobak_payne_drawing and straight_line_drawing completely inaccessible.

3. No diagnostic on bipartite failure — pgr_bipartite returns an empty set for 
   non-bipartite graphs with no information about the offending cycle.

TBD based on your proposal

## Deliverables

Proposed:
- Implementation of pgr_makeBiconnectedPlanar()
- Implementation of pgr_makeMaximalPlanar()
- Stretch goal: pgr_findOddCycle()
- Code with clear comments following pgRouting style guides
- User documentation (RST format) for each new function
- pgTap test cases for all functions
- Weekly wiki progress reports
- Detailed reports for midterm and final evaluations

Delivered:
Link to PR or to Tag based on the final status

## Detailed Proposal 

[Link to proposal pdf](https://docs.google.com/document/d/1oBRIi2BeM8xjnd8vazMc8FYTTlOw9RRExNLy7aQS_Do/edit?tab=t.0)

</details>

## Participants

| Title | GitHub Handle | Name |
|------|--------------|------|
| 1st Mentor | [@krashish8](https://github.com/krashish8) | Ashish Kumar |
| 2nd Mentor | [@cvvergara](https://github.com/cvvergara) | Vicky Vergara|
| 3rd Mentor | [@robe2](https://github.com/robe2)     | Regina Obe  |
| Student Developer | [@Mohit242-bit](https://github.com/Mohit242-bit) | Mohit Rawat |

# Timeline & weekly report
Note: in reverse order: the most recent is first

## Second Coding Period 

<details>
<summary> week 9 </summary>
### Week 9 
Dates: (TBD)


Proposed:
TDB copy of proposal timeline

Plan for the week:
- TBD
- TBD

Report:

- [ ] foo
- [ ] bar

[Link to report mail](TBD)

</details>


<details>
<summary> week 8 </summary>
### Week 8 
Dates: (TBD)

Proposed:
TDB copy of proposal timeline

Plan for the week:
- TBD
- TBD


Report:

- [ ] foo
- [ ] bar
[Link to report mail](TBD)

</details>

<details>
<summary> week 7 </summary>

### Week 7
Dates: (TBD)

Proposed:
TDB copy of proposal timeline

Plan for the week:
- TBD
- TBD

Report:

- [ ] foo
- [ ] bar

[Link to report mail](TBD)


</details>

<details>
<summary> week 6 </summary>

### Week 6 
Dates: (TBD)

[Link to report mail](TBD)

Proposed:

TDB copy of proposal timeline

Plan for the week:
- TBD
- TBD


Report:

- [ ] foo
- [ ] bar

[Link to report mail](TBD)
</details>

<details>
<summary> week 5 </summary>

### Week 5 
Dates: (TBD)

Proposed:
TDB copy of proposal timeline

Plan for the week:
- TBD
- TBD


Report:

- [ ] foo
- [ ] bar

[Link to report mail](TBD)
</details>

<details>
<summary> week 4 </summary>

### Week 4
Dates: (TBD)

Proposed:
TDB copy of proposal timeline

Plan for the week:
- TBD
- TBD

Report:

- [ ] foo
- [ ] bar
[Link to report mail](TBD)
</details>

<details>
<summary> week 3 </summary>

### Week 3 
Dates: (TBD)

Proposed:
TDB copy of proposal timeline

Plan for the week:
- TBD
- TBD


Report:

- [ ] foo
- [ ] bar

[Link to report mail](TBD)
</details>

<details>
<summary> week 2 </summary>

### Week 2
Dates: (TBD)

Proposed:
TDB copy of proposal timeline

Plan for the week:
- TBD
- TBD


Report:

- [ ] foo
- [ ] bar

[Link to report mail](TBD)
</details>

<details>
<summary> week 1 </summary>

### Week 1 
Dates: (May 25 ~ May 31)

Proposed:
TDB copy of proposal timeline

Report:

- [ ] foo
- [ ] bar

[Link to report mail](TBD)
</details>


## Community Bonding Period

<details>
<summary> Bonding period </summary>

> Here goes what you planned as bonding period on your proposal


### Week -1 

> TBD List of activities you performed

- [ ] foo
- [ ] bar

### Week -2 

> TBD List of activities you performed

- [ ] foo
- [ ] bar

### Week -3

> TBD List of activities you performed: 
- [ ] Bonding period meeting
- [ ] Prepare Wiki
- [ ] foo
- [ ] bar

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


# References

