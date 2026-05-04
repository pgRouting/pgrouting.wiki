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
This project aims to implement the Maximum Weighted Matching Algorithm from the Boost Graph Library into pgRouting, 
is an algorithm for finding an optimal set of independent
edges in a weighted graph such that the sum of their weights is maximized. The algorithm
generates an optimal pairing of vertices that maximizes the total relationship value,
improving the efficiency of resource allocation, fleet management, and complex
assignment problems. The algorithm works by iteratively discovering augmenting paths
and resolving odd-length cycles (using strategies like Edmonds' blossom shrinking) to
systematically pair graph vertices, with a typical time complexity of O(V3
) and space
complexity of O(V + E), where V is the number of vertices and E is the number of edges.
This implementation will enhance pgRouting's capabilities in combinatorial optimization,
benefiting applications that require advanced pairing and relationship maximization.

## State of the Project Before GSoC
Until now, maximum weighted matching has not been implemented in pgRouting. However,
among the graph algorithms provided by the Boost C++ Libraries, no matching-related
algorithm has been integrated into pgRouting so far.

## Deliverables
* Implementation of pgr_maximumWeightedMatching().
* Code with clear and essential comments, following style guides and best practices.
* User documentation for the new function.
* Basic pgTap test cases.
* A wiki page detailing weekly progress.
* Detailed reports for the first and final evaluations.

## Detailed Proposal
[Detailed Proposal link](https://docs.google.com/document/d/1zvnO1yz1xscrFV88tyQqPapHS7rDEmiAXWwpWzWir60/edit?usp=sharing)

## Participants

| Title | GitHub Handle | Name |
|------|--------------|------|
| 1st Mentor | [@krashish8](https://github.com/krashish8) | Ashish Kumar |
| 2nd Mentor | [@cvvergara](https://github.com/cvvergara) | Vicky Vergara|
| Student Developer | [@mayurgalhate](https://github.com/mayurgalhate) | Mayur Galhate |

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
