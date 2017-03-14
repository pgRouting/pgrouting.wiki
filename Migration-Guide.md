Table of Contents


## Migrating from 2.0 to 2.1

## Developers functions

The following functions were deprecated an no longer maintained.


### pgr_getColumnName

One of the parameters is the column name, return the column name parameter.


### pgr_getTableName

The parameters is the table name, return the parameter.


### pgr_isColumnIndexed

This SQL lists the indexes on the table

```
SELECT * FROM pg_indexes WHERE tablename = 'edge_table';
```

## pgr_quote_ident

Use postgreSQL function `quote_ident`

### pgr_versionless

Here is a link on how to compare versions using postgreSQL
http://stackoverflow.com/questions/24223729/compare-software-version-in-postgres

### pgr_startPoint

Use postGIS function ST_StartPoint

### pgr_endPoint

Use postGIS function ST_EndPoint


### pgr_pointToId

given 'my_table' with the columns (gid, my_point_geom)
```
SELECT gid AS id
FROM  my_table
WHERE ST_Equals( my_point_geom, ST_SetSRID(ST_Point(-71.1043443253471, 42.3150676015829),4326))
```

### pgr_isColumnInTable

To see if `the_column` is in the table `my_table`

```
SELECT count(*) = 1
FROM information_schema.columns
WHERE table_name='my_table' and column_name = 'the_column';
```

