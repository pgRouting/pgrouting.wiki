## Biography
* Name: Sarthak Agarwal
* Country: India
* School: International Institute Of Information Technology- Hyderabad
* Degree: B.Tech in CSE and MS by Research in CSE
* Email : sarthak0415@gmail.com , sarthak.a@research.iiit.ac.in 


## GSoC project
* [Project Proposal](https://www.google-melange.com/gsoc/proposal/review/student/google/gsoc2015/sarthak0415/5629499534213120)
* Repository [pgrouting/sarthak-0415](https://github.com/sarthak-0415/pgrouting/tree/sarthak-0415)

## My Status Reports
* [Week 1] (https://github.com/pgRouting/pgrouting/wiki/Week-%231-Report)
* [Week 2] (https://github.com/pgRouting/pgrouting/wiki/Week-%232-Report)
* [Week 3] (https://github.com/pgRouting/pgrouting/wiki/Week-%233-Report)
* [Week 4] (https://github.com/pgRouting/pgrouting/wiki/Week-%234-Report)
* [Week 5] (https://github.com/pgRouting/pgrouting/wiki/Week-%235-Report)
* [Week 6] (https://github.com/pgRouting/pgrouting/wiki/Week-%236-Report)
* [Week 7 & 8](https://github.com/pgRouting/pgrouting/wiki/Week-%237-and-%238-report)
* [Week 9] (https://github.com/pgRouting/pgrouting/wiki/Week-%239-Report)
* [Week 10] (https://github.com/pgRouting/pgrouting/wiki/Week-%2310-Report)
* [Week 11] (https://github.com/pgRouting/pgrouting/wiki/Week-%2311-report)
* [Week 12](https://github.com/pgRouting/pgrouting/wiki/Week-%2312-Report)

* [Week 1](#report-1)
* [Week 2](#report-2)
* [Week 3](#report-3)
* [Week 4](#report-4)
* [Week 5](#report-5)
* [Week 6](#report-6)
* [Week 7 & 8](#report-7)
* [Week 9](#report-8)
* [Week 10](#report-9)
* [Week 11](#report-10)
* [Week 12](#report-11)

# Report 6

## My initial plan: 

* Complete the wiki filling task.
* Study more on boost.geomtery and start coding it.
* Complete the mid term evaluation quiz.
* complete the gsoc challenge.

## What did i do this week?
* Compiled and Uploaded notes of prog_options on osm2pgRoting wiki.
* Read the documentation of boost.geomtery.
* Read the whole code base of osm2pgrouting and sorted where boost.geometry can be applied.
* Prepared initially wiki pages for OSM TAGS
* My term evaluation quiz for 2 days.
* Gsoc-challenge code for program options coded.

## What will I be working on next week? 
* better wiki for tags
* add issue on issues page.

## Did I meet with any stumbling blocks?
* No, not this week

# Report 5

## My initial plan: 

  *   Complete the code for program options
  *   Merge the code with the existing code.
  *   Compile the code
  *   Meeting with the mentor
  *   Complete the work on wiki 

## What did i do this week?
* Completed the code for prog_options as per requirments.
* Changed the whole code to remove taking options from config file.[link](https://github.com/sarthak-0415/osm2pgrouting/blob/gsoc-develop/src/prog_options.cpp)
* divided the code into different modules and divided the options into different groups.[link](https://github.com/sarthak-0415/osm2pgrouting/blob/gsoc-develop/src/osm2pgrouting.cpp)
* Coded the make file to compile the code.[link](https://github.com/sarthak-0415/osm2pgrouting/blob/gsoc-develop/CMakeLists.txt)
* Compiled the code and pushed it to the repo.[link](https://github.com/sarthak-0415/osm2pgrouting/blob/gsoc-develop/run.sh)
* Studied the whole code base of osm2pgRouting to understand the scope of boost.geometry in it.
* Tried to understand what each file does.
* studied about osm tags. prepared notes.
* studied about boost.geometry
* Meeting with the mentor 4 times this week each of 4 hours.

## What will I be working on next week? 
* Complete the wiki filling task.
* Study more on boost.geomtery and start coding it

## Did I meet with any stumbling blocks?
* I couldn't find any file in the code base of osm2pgRouting where we can include boost.geomtery.
* I had issues compiling with Cmake, but my mentor helped me out

# Report 4

## My initial plan: 

  *   To understand how boost works.
  *   Meeting with the mentor
  *   To work on issues created on osm2pgrouting repo about program_options. 
  *   Understanding the osm2pgRouting architecture.
  *   Work on wiki 

## What did i do this week?
* Meeting with the mentor on Tuesday for 6 Hours.
* Readn and Tested first program_options from boost libabry.[link] (https://github.com/sarthak-0415/program_options/blob/develop/example/osm2pgrouting_program_options.cpp)
* Coded the first phase of program_options for osm2pgRouting [link] (https://github.com/sarthak-0415/osm2pgrouting/blob/gsoc-develop/src/prog_options.cpp)
* Tried to integrate the code with the exisiting osm2pgRouting.cpp [link] (https://github.com/sarthak-0415/osm2pgrouting/blob/gsoc-develop/src/osm2pgrouting.cpp)

## What will I be working on next week? 
* start filling the wiki about [osm tags](http://wiki.openstreetmap.org/wiki/Tags)focusing on the tags osrm uses [here](https://github.com/Project-OSRM/osrm-backend/blob/master/profiles/car.lua)
* Yet to be decided

## Did I meet with any stumbling blocks?
* Not as of now, some of them were posted as issue

# Report 3

## My initial plan: 

  *   To understand how boost works.
  *   Fork osm2pgrouting repo.
  *   To work on issues created on osm2pgrouting repo. 
  *   Understanding the osm2pgRouting architecture. 

## What did i do this week?
* I was busy this week with FOSS4G India conference so contribute much to GSOC
* Here is the abstract of the paper presented at the conference : With the increased shift towards GeoSpatial Web Services on both the Web and mobile platforms especially in the user-centric services, there is a need to improve the query response time.
This paper attempt to evaluate the performance of an existing NoSQL database and SQL database with respect to LineIntersection problem across a range of databases.
SQL databases face scalability and agility challenges and fail to take the advantage of the cheap memory and processing power available these days. While NoSQL databases can handle the rise in the data stored and frequency at which it is accessed and processed which are essential features needed in a multiple geospatial data where we do not need a fixed schema(geometry) and fixed data size.
For this comparative study, MongoDB is the NoSQL engine while the PostGIS is the chosen SQL engine. The dataset consisted of two independent layers of horizontal lines and vertical lines with incremental lengths and their size varied from ten lines to ten thousand lines in each layer. All the data in the analysis was processed using In-memory and no secondary memory was used.
Initial results suggest that MongoDB performs better by an average factor of 25x which increases exponentially as the data size increases in both indexed and non-indexed operations. Given these results NoSQL databases may be better stated for simultaneous multiple-user query systems including Web-GIS and mobile-GIS. Further studies are required to understand the full potential of NoSQL databases across various geometries and spatial query types.

## What will I be working on next week? 
* start filling the wiki about [osm tags](http://wiki.openstreetmap.org/wiki/Tags)focusing on the tags osrm uses [here](https://github.com/Project-OSRM/osrm-backend/blob/master/profiles/car.lua)
* Meeting with mentor on monday, tuesday and wednesday
* start to code the program::options
* start filling the wiki about [osm tags](http://wiki.openstreetmap.org/wiki/Tags)focusing on the tags osrm uses [here](https://github.com/Project-OSRM/osrm-backend/blob/master/profiles/car.lua)
* Thursday and Friday work on the wiki


## Did I meet with any stumbling blocks?
* Boost is new to me so I have implementation doubts which I will ask my mentor after full research.

# Report 2

## My initial plan: 

  *   To understand how boost works.
  *   Fork osm2pgrouting repo.
  *   To work on issues created on osm2pgrouting repo. 
  *   Understanding the osm2pgRouting architecture. 

## What did i do this week?

* 90 mins meeting with the mentor discussing on implementation details and issues already raised
* Forked the osm2pgrouting [repo](https://github.com/sarthak-0415/osm2pgrouting/tree/develop ) and read the code.
* Study the current implementation of osm2pgrouting tool.
* Study [this](http://www.boost.org/doc/libs/1_58_0/doc/html/program_options/overview.html) link on boost library and implemented some examples although I am not very clear how they are working
* Worked on issue [#42](https://github.com/pgRouting/osm2pgrouting/issues/42) and [#43](https://github.com/pgRouting/osm2pgrouting/issues/43) and other related issues and they will be resolved by next week.

## What will I be working on next week? 
* I am presenting a paper at [FOSS4G India](http://foss4gindia.in/) conference, So I will be occupied in the conference for some time.
* start filling the wiki about [osm tags](http://wiki.openstreetmap.org/wiki/Tags)focusing on the tags osrm uses [here](https://github.com/Project-OSRM/osrm-backend/blob/master/profiles/car.lua)


## Did I meet with any stumbling blocks?
* Boost is new to me so I have implementation doubts which I will ask my mentor after full research.

# Report 1

## My initial plan: 

  *   To install everything perfectly.
  *   To Study the problem carefully. 
  *   Understanding the pgRouting architecture. 

## What did i do this week?

* Setup a personal wiki or blog for weekly updates and project discussions.
* Study the current implementation of osm2pgrouting tool.
* Research on different implementation of tool.OSRM have a similar tool so read their wiki pages to understand the implementation

## What will I be working on next week? 
* Set up a OSRM server to run the application.
* Study in detail their process of EXTRACTING data from OSM

## Did I meet with any stumbling blocks?
* No, not until now .

