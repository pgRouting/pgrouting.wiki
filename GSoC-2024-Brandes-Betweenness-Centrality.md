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
         * [Week -1](#week--1)
         * [Week 0](#week-0)
      * [First Coding Period](#first-coding-period)
         * [Week 1](#week-1)
         * [Week 2](#week-2)
         * [Week 3](#week-3)
         * [Week 4 (Plan X hours)](#week-4)
      * [Second Coding Period](#second-coding-period)
         * [Week 5](#week-5)
         * [Week 6](#week-6)
         * [Week 7](#week-7)
         * [Week 8](#week-8)
      * [Third Coding Period](#third-coding-period)
         * [Week 9](#week-9)
         * [Week 10](#week-10)
         * [Week 11](#week-11)
         * [Week 12](#week-12)
   * [Log of Pull Requests](#log-of-pull-requests)
   * [Slides](#slides)
   * [Final Report](#final-report)
   * [Weekly Reports](#weekly-reports)
      * [Third Evaluation Period](#third-evaluation-period)
         * [Week 12](#week-12)
         * [Week 11](#week-11)
         * [Week 10](#week-10)
         * [Week 9](#week-9)
      * [Second Evaluation Period](#second-evaluation-period)
         * [Week 8](#week-8)
         * [Week 7](#week-7)
         * [Week 6](#week-6)
         * [Week 5](#week-5)
      * [First Evaluation Period](#first-evaluation-period)
         * [Week 4](#week-4)
         * [Week 3](#week-3)
         * [Week 2](#week-2)
         * [Week 1](#week-1)
      * [Community Bonding Period](#community-bonding-period)
         * [Week 0](#week-0)
         * [Week -1](#week--1)
         * [Meeting Discussions](#meeting-discussions)
         * [Tasks](#tasks)
      * [Pre-Bonding Period](#pre-bonding-period)
   * [References](#references)

# Proposal

## Brief Description

The project aims to add the following algorithm to in pgRouting during GSoC 2024:

* **Brandes Betweenness Centrality**

  * Betweenness centrality is a measure of node importance based on the number of shortest paths between other node pairs that pass through that node.
  * Brandes's algorithm exploits the sparse nature of typical real-world graphs, and computes the betweenness centrality score for all vertices in the graph
  * It is implemented in the Boost Graph Library as **Boost::brandes_betweenness_centrality**
  * It works **O(VE)** for unweighted graphs and **O(VE + V(V+E) log V)** for weighted graphs. The space complexity is **O(VE)**. 
[V = number of vertices of the graph; E = number of edges of the graph]



## State of the Project Before GSoC

Currently there are no algorithms in pgRouting which compute Graph Metrics like  betweenness centrality, bandwidth etc.

## Deliverables

* Implementation of pgr_brandesBetweennessCentrality()
* Code with detailed and essential comments following the style guide and best practices
* User’s documentation of the function
* Basic pgTap test cases
* A wiki page detailing weekly progress
* Detailed report for the first and final evaluations



## Detailed Proposal 

[Detailed Proposal Link (Google Doc)](https://docs.google.com/document/d/1RAfzWgrFpuutzdVKyVAwk3D_xIdlG5MhGh0vdNkWTiQ/edit?pli=1#heading=h.7seqzqurgvux)

## Participants

| Title | GitHub Handle | Name |
| ----- | ------------- | ---- |
| 1st Mentor | TBD| TBD |
| 2nd Mentor | TBD | TBD |
| Student Developer | TBD | TBD |

# Timeline

## Community Bonding Period

TBD

### Week -1

TBD

### Week 0

TBD

## First Coding Period

### Week 1

TBD

### Week 2

TBD

### Week 3

TBD

### Week 4

TBD

## Second Coding Period

### Week 5 

TBD

### Week 6 

TBD

### Week 7 

TBD

### Week 8 

TBD

## Third Coding Period

### Week 9

TBD

### Week 10  

TBD

### Week 11  

TBD

### Week 12 

TBD

# Log of Pull Requests

Link to all the Pull Requests made in GSoC-pgRouting repository

| Pull Request | Description | Date | Status |
| ------------ | ----------- | ---- | ------ |
|     TBD      |     TBD     | TBD  |  TBD   |

# Slides

TBD

# Final Report

TBD

# Weekly Reports

## Third Evaluation Period

### Week 12

TBD

### Week 11 

TBD

### Week 10 

TBD

### Week 9 

TBD

### Week 8

TBD

### Week 7

TBD

### Week 6

TBD

### Week 5

TBD

## First Evaluation Period

### Week 4

TBD

### Week 3 

TBD

### Week 2 

TBD

### Week 1  

TBD

## Community Bonding Period

TBD

### Week 0

TBD

### Week -1 

TBD

### Meeting Discussions

TBD

### Tasks

TBD

## Pre-Bonding Period

TBD

# References

TBD