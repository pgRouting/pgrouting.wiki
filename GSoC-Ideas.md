So you are interested in becoming a Google Summer of Code student, This is great! but what should you do to improve your chances of being selected? We recommend reading [THIS](https://wiki.osgeo.org/wiki/Google_Summer_of_Code_Recommendations_for_Students) to start with.

* Remember to be proactive
* Pick a bug or ask for one and work on fixing it so you learn the product and development environment
* Discuss your ideas on the [pgrouting-dev list](http://lists.osgeo.org/mailman/listinfo/pgrouting-dev)
* The best GSoC idea is **YOUR idea**! something that you are really interested in developing.

pgRouting project related code:

* osm2pgrouting
* pgRouting
* pgrouting layers for Qgis

To give you an idea about possible pgRouting GSoC topics:

* Improve osm2pgrouting import tool for OpenStreetMap data
  - Can it be done using libosmium?? rewrite
  - How to import restrictions?? currently restrictions are not processed. 
* Create a pgrouting2osm export tool so data can be moved to OSRM engine
  - currently there is no such tool!

* Multi-modal path planning (see https://github.com/Ifsttar/Tempus)
* Implement generic driving directions add-on to pgRouting
* Vehicle Routing Problem Algorithms
  * Vehicle Routing Problem: Pickup and Delivery
  * Vehicle Routing Problem: Pickup and Delivery with LIFO
  * Vehicle Routing Problem with Multiple Trips    
  * Truck & Trailer routing problem
  * Museum visitor routing problem
  * Capacitated location routing problem
  * Orienteering routing problem
  * Support for multiple capacities
  * Support for variable priorities (order, vehicle)
* "Chinese Postman Problem"
* Asymmetric TSP
* C++ Boost graph algorithms(http://www.boost.org/doc/libs/1_46_0/libs/graph/doc/table_of_contents.html)
  * Set up the algorithms to be used with pgRouting
* Continue work on Contraction Hierarchies
* Consider collaboration with OSRM
* Other ideas? We are always interested in other ideas that potential students want to present. So please don't be shy, contact the pgrouting-dev mailing list and introduce yourself and your idea.

### pgRouting's GSoC Mentors for 2017

* Stephen Woodbridge: https://github.com/woodbri Mentor/co-mentored in 2009, 2010, 2011, 2012, 2013, 2014
* Daniel Kastl: https://github.com/dkastl Mentor/co-mentored in 2009, 2010, 2011, 2012, 2013, 2014, 2015, 2016
* Vicky Vergara: https://github.com/cvvergara Mentor/co-mentored in 2015, 2016
* Rohith Reddy: https://github.com/sankepallyrohithreddy GSoC-student 2016

## Completed in prior years
See a list of projects on [pgRouting's Google Summer of Code site](https://github.com/pgRouting/pgrouting/wiki/Google-Summer-of-Code).

## How to get started
If you're interested, you you should introduce yourself and your project idea on the [pgRouting Developer mailing list](http://lists.osgeo.org/mailman/listinfo/pgrouting-dev). Read our wiki pages for developers and debugging and ask for help if you get stuck.

**From GSoC 2015 we require applicants to pick a [pgRouting issue](https://github.com/pgRouting/pgrouting/issues), propose a solution and submit a pull request.** That way we can see, that you have a Github account, are familiar with the development tools and that you have taken a closer look to pgRouting source code.

Further information on the [OSGeo Wiki](http://wiki.osgeo.org/wiki/Google_Summer_of_Code_2015). The [GSoC 2012](http://wiki.osgeo.org/wiki/OpenRouter_2012_SOC_Ideas) Ideas page is outdated but still available.