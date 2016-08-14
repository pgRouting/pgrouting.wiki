##My initial plan
* Design a generic template model for contraction, which supports the addition of new
  contraction techniques.

##What did I do this week?
* Discussion with the mentor about the implementation of the contraction framework.
* Implemented a contraction graph class which inherits the base graph class.
 - Added functions and attributes to this class which are used in contraction.
 - This class represents the contracted graph.
* Formulated the inputs and outputs of the contraction query.
* Implemented functions which validate the inputs and notify the user about the invalid inputs.
* Added more functionality to the Identifiers class
  - Implemented iterators.
  - Implemented size() function.
* Implemented a class for dead end contraction to understand and design the contraction framework.
* Wrote unit tests for dead end contraction.

##What will I be working on next week?
* Analyse the dead end contraction class to implement the contraction framework.
* Design and implement the structures and functions for the framework.

##Did I meet with any stumbling blocks?
* I had a problem in identifying the code that lead to server crash. After discussion with my mentor Vicky Vergara, I learned to identify the code responsible for server crash.
* I had a problem in testing the functionality of dead end contraction which was solved my making unit tests as suggested by my mentor Vicky Vergara.
* At the moment I’m not blocked.
