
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
| 3rd Mentor | [@robe2](https://github.com/robe2)     | Regina Obe  |
| Student Developer | [@mayurgalhate](https://github.com/mayurgalhate) | Mayur Galhate |