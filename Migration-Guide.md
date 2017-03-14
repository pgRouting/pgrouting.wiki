#### Table of Contents

* [Migrating from 2.0 to 2.1](#migrating-from-20-to-21)
  * [pgRouting Functions](#pgrouting-functions)
    * [pgr_dijkstra](#pgr_dijkstra)
    * [pgr_drivingDistance](#pgr_drivingdistance)
    * [pgr_KSP](#pgr_ksp) -- TODO
    * [pgr_createTopology](#pgr_createtopology)
    * [pgr_alphaShape](#pgr_alphashape)
  * [Developers Functions](#developers-functions)
    * [pgr_getColumnName](#pgr_getcolumnname)
    * [pgr_getTableName](#pgr_gettablename)
    * [pgr_isColumnIndexed](#pgr_iscolumnindexed)
    * [pgr_isColumnInTable](#pgr_iscolumnintable)
    * [pgr_quote_ident](#pgr_quote_ident)
    * [pgr_versionless](#pgr_versionless)
    * [pgr_startPoint](#pgr_startpoint)
    * [pgr_endPoint](#pgr_endpoint)
    


# Migrating from 2.0 to 2.1

## pgRouting functions


[Top](#table-of-contents)

### pgr_dijkstra
* Availability: 2.0.0
* Signature Changed: 2.1.0
* A parameter was removed

**How to detect that it needs migration**

  *  when the output columns are `(seq, id1, id2, cost)`
  *  when the` pgr_dijkstra` ends with two boolean values
  *  when the inner query columns need casting

**What to do**

* Adjust the returning to the new column names `(seq, path_seq, node, edge, cost, agg_cost)`
  * id1 is now node
  * id2 is now edge
* Remove the inner query casting
* Remove any contradiction
  * When the last boolean value has a value false: physically the column `reverse_cost` must **not** exist in the inner query
  * When the last boolean value has a value true: physically the column `reverse_cost` must exist in the inner query
* Remove the last boolean value

**Example**

```
SELECT seq, id1, id2, cost FROM pgr_dijkstra(
    'SELECT id::INTEGER, source::INTEGER, target::INTEGER, cost, reverse_cost
     FROM edge_table',
    4, 10, true, false);
```
migrates to
```
SELECT seq, path_seq, node, edge, cost, agg_cost FROM pgr_dijkstra(
    'SELECT id, source, target, cost
     FROM edge_table',
    4, 10, true);
```

[Top](#table-of-contents)

### pgr_drivingDistance

* Availability: 2.0.0
* Signature Changed: 2.1.0
* A parameter was removed

**How to detect that it needs migration**

  *  when the output columns are `(seq, id1, id2, cost)`
  *  when the` pgr_drivingDistance` ends with two boolean values
  *  when the inner query columns need casting

**What to do**

* Adjust the returning to the new column names `(seq, node, edge, cost, agg_cost)`
  * id1 is now node
  * id2 is now edge and was not considered useful, now its part of a spanning tree
* Remove the inner query casting
* Remove any contradiction
  * When the last boolean value has a value false: physically the column `reverse_cost` must **not** exist in the inner query
  * When the last boolean value has a value true: physically the column `reverse_cost` must exist in the inner query
* Remove the last boolean value

**Example**

```
SELECT seq, id1, id2, cost FROM pgr_drivingDistance(
    'SELECT id::INTEGER, source::INTEGER, target::INTEGER, cost, reverse_cost
     FROM edge_table',
    4, 3, true, false);
```
migrates to
```
SELECT seq, path_seq, node, edge, cost, agg_cost FROM pgr_drivingDistance(
    'SELECT id, source, target, cost
     FROM edge_table',
    4, 3, true);
```

[Top](#table-of-contents)

### pgr_createTopology

* Availability: 2.0.0
* Signature Changed: 2.1.0
* An extra parameter was added

**What to do**

Nothing

[Top](#table-of-contents)

### pgr_alphaShape

* Availability: 2.0.0
* Signature Changed: 2.1.0
* An extra parameter was added

**What to do**

Nothing

[Top](#table-of-contents)

## Developers functions

The following functions are deprecated and no longer maintained.

### pgr_getColumnName

* Availability: 2.0.0
* Deprecated: 2.1.0

**what to do**

One of the parameters is the column name
* Its like having `f(x,y) returns y`
* Instead of calling the function, use the second parameter

[Top](#table-of-contents)



### pgr_getTableName

* Availability: 2.0.0
* Deprecated: 2.1.0

**what to do**

The parameters is the table name:

* Its like having `f(x) returns x`
* Instead of calling the function, use the parameter

[Top](#table-of-contents)


### pgr_isColumnIndexed

* Availability: 2.0.0
* Deprecated: 2.1.0

**what to do**

This SQL lists the indexes on the table, Modify to suit your needs

```
SELECT * FROM pg_indexes WHERE tablename = 'edge_table';
```

[Top](#table-of-contents)



### pgr_isColumnInTable

* Availability: 2.0.0
* Deprecated: 2.1.0

**what to do**

To see if `the_column` is in the table `my_table`

```
SELECT count(*) = 1
FROM information_schema.columns
WHERE table_name='my_table' and column_name = 'the_column';
```

[Top](#table-of-contents)



### pgr_quote_ident

* Availability: 2.0.0
* Deprecated: 2.1.0

**what to do**

Use postgreSQL function `quote_ident` instead.

[Top](#table-of-contents)


### pgr_versionless

* Availability: 2.0.0
* Deprecated: 2.1.0

**what to do**

Here is a link on how to [compare versions using postgreSQL](
http://stackoverflow.com/questions/24223729/compare-software-version-in-postgres)

* Use the method of your choice

[Top](#table-of-contents)


### pgr_startPoint

* Availability: 2.0.0
* Deprecated: 2.1.0

**what to do**

* Use postGIS function `ST_StartPoint` instead

[Top](#table-of-contents)


### pgr_endPoint

* Availability: 2.0.0
* Deprecated: 2.1.0

**what to do**

Use postGIS function `ST_EndPoint` instead

[Top](#table-of-contents)

