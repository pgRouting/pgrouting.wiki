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

Currently, pgRouting does not provide functions for planar face extraction or k-core decomposition. While these algorithms are available in the Boost Graph Library, they have not yet been integrated into pgRouting.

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

[Proposal link](https://docs.google.com/document/d/1bMHBGcnJSAX1s9eXC24z7CT7mVBbxZb6/edit?usp=sharing&ouid=105293172083504329582&rtpof=true&sd=true)

Proposed:
TBD based on your proposal

Delivered:
Link to PR or to Tag based on the final status

## Detailed Proposal 

Link to proposal pdf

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

