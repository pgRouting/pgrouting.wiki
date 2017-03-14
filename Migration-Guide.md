#### Table of Contents

* [Migrating from 2.0 to 2.1](#migrating-from-20-to-21)
  * [pgRouting Functions](#pgrouting-functions)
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


### pgr_getTableName

* Availability: 2.0.0
* Deprecated: 2.1.0

**what to do**

The parameters is the table name:

* Its like having `f(x) returns x`
* Instead of calling the function, use the parameter

### pgr_isColumnIndexed

* Availability: 2.0.0
* Deprecated: 2.1.0

**what to do**

This SQL lists the indexes on the table, Modify to suit your needs

```
SELECT * FROM pg_indexes WHERE tablename = 'edge_table';
```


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


### pgr_quote_ident

* Availability: 2.0.0
* Deprecated: 2.1.0

**what to do**

Use postgreSQL function `quote_ident` instead.

### pgr_versionless

* Availability: 2.0.0
* Deprecated: 2.1.0

**what to do**

Here is a link on how to [compare versions using postgreSQL](
http://stackoverflow.com/questions/24223729/compare-software-version-in-postgres)

*Use the method of your choice

### pgr_startPoint

* Availability: 2.0.0
* Deprecated: 2.1.0

**what to do**

* Use postGIS function `ST_StartPoint` instead

### pgr_endPoint

* Availability: 2.0.0
* Deprecated: 2.1.0

**what to do**

Use postGIS function `ST_EndPoint` instead

