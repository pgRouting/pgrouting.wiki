# Table of Contents
- [Proposal]()
  - [Brief Description]()
  - [State of the Project Before GSoC]()
  - [Benefits to the Community]()
  - [Deliverables]()
  - [Detailed Proposal]()
- [Participants]()
- [Weekly Report and Plan]()
  - [Community Bonding Period (May 4 - May 28)]()
  - [First Coding Period (May 29 -  July 10)]()
    - [ Week 1(May 29 - Jun 4)]()
    - [ Week 2(Jun 5 - Jun 11)]()
    - [ Week 3(Jun 12- Jun 18)]()
    - [ Week 4(Jun 19 - Jun 25)]()
    - [ Week 5(Jun 26 - Jul 2)]()
    - [ Week 6(Jul 3 - Jul 9)]()
  - [First Evaluation Period(July 10 - July 14)]()
  - [Second Coding Period(July 14 - Aug 21)]()
    - [ Week 7(Jul 14 -Jul 16)]()
    - [ Week 8(Jul 17 - Jul 23)]()
    - [ Week 9(Jul 24 -Jul 30)]()
    - [ Week 10(Jul 31 -Aug 6)]()
    - [ Week 11(Aug 7 - Aug 13)]()
    - [ Week 12(Aug 14 - Aug 20)]()
  - [Final Evaluation Period(Aug 21 - 28)]()
- [Log of Pull Requests]()
- [Final Report]()
# proposal
## Brief Description
This project aims to enhance the functionality of the pgr_withPointsDD function in pgRouting  by improving the 'driver_side' optional parameter, adding a result column and normalizing the output. And all overloads will be implemented(Single vertex & Multiple vertices).
The pgr_withPointsDD function modifies the graph to include points and using Dijkstra algorithm, extracts all the nodes and points that have costs less than or equal to the value from the starting point. The edges extracted will conform to the corresponding spanning tree.

## State of the Project Before GSoC
Signature of current pgr_withPointsDD function:
```
pgr_withPointsDD(Edges SQL, Points SQL, root vid, distance, [options A])
pgr_withPointsDD(Edges SQL, Points SQL, root vids, distance, [options B])
options A: [directed, driving_side, details]
options B: [directed, driving_side, details, equicost]
RETURNS SET OF (seq, [start_vid], node, edge, cost, agg_cost)
OR EMPTY SET
```
While the pgr_withPointsDD function has been successfully implemented, further improvements are necessary. Specifically, the result columns need to include depth of node, and the 'driver_side' optional parameter requires refinement to enhance routing control and accuracy. Additionally, normalizing the output of all overloads will make the function more user-friendly.<br>
The pgr_withPointDD function will likely officially be part of the next major release, so it is very important to overload and improve it.

## Benefits to the Community
- The pgr_withPointsDD function is, in fact, the pgr_drivingDistance function equipped to handle routing issues where the inputs are custom points rather than existing nodes in the graph. This makes it better suited for use in real-world scenarios, providing more practical routing solutions.
- Standardize the output of the function pgr_withPointsDD by adding a column to make the returns including the depth of node, so that it has a unified output with other DD functions and expand the usability of the function.
- Improve documentation on how to migrate to new features, making it easy for users and other developers to adapt to the new overloaded function.

## Deliverables
- pgr_withPointsDD with all overloads:
  - single vertex
  - multiple vertices
- driving_side CHAR:
  - Before:<br>
Value in `[r, l, b]` indicating if the driving side is:<br>
`r` for right driving side.<br>
`l` for left driving side.<br>
`b` for both.<br>
  - After:
Value in `[r, R, L, l]` indicating if the driving side is:<br>
`r,R` for right driving side<br>
`l,L` for left driving side<br>
Any other value (including NULL) will be considered as r<br>
- Return columns on all overloads:
  - Before: `seq, [start_vid], node, edge, cost, agg_cost`
  - After: `seq, depth, start_vid, node, edge, cost, agg_cost`

- Users Documentation of the function.
- Documentation on how to migrate to the new function.
- pgTap test cases.

## Detailed Proposal
[Detailed Proposal in PDF format](https://docs.google.com/document/d/1VWK160wBRkO52bMT_hvN-_Ur_-BXl-AKA_ddBjK9dCo/edit?usp=sharing)

## Participants
|Title|GitHub Handle|Name|
|----|----|----|
|1st Mentor|[@]()|Vicky Vergara|
|2nd Mentor|[@]()|Regina Obe|
|Student Developer|[@]()|Yige Huang|

# Weekly Report And Plan
## Community Bonding Period (May 4 - May 28)
## First Coding Period (May 29 -  July 10)
### Week 1(May 29 - Jun 4)
### Week 2(Jun 5 - Jun 11)
### Week 3(Jun 12- Jun 18)
### Week 4(Jun 19 - Jun 25)
### Week 5(Jun 26 - Jul 2)
### Week 6(Jul 3 - Jul 9)
## First Evaluation Period(July 10 - July 14)
## Second Coding Period(July 14 - Aug 21)
### Week 7(Jul 14 -Jul 16)
### Week 8(Jul 17 - Jul 23)
### Week 9(Jul 24 -Jul 30)
### Week 10(Jul 31 -Aug 6)
### Week 11(Aug 7 - Aug 13)
### Week 12(Aug 14 - Aug 20)
## Final Evaluation Period(Aug 21 - 28)

# Log of Pull Requests

# Final Report
