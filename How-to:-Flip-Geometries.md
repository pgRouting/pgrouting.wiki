Problem:

After making a query and getting a path, when the application needs the geometries, sometimes there is a need to flip some geometries when the edge used is in the opposite direction of the original LINESTRING geometry, for example when using arrows.

For example:

```
CREATE VIEW route_from2To3_1 AS
WITH
dijkstra AS (SELECT * FROM pgr_dijkstra('
    SELECT id,
        source, target,
        cost, reverse_cost
        FROM edge_table',
    2, 3, true))
SELECT seq, the_geom AS route_geom FROM dijkstra
   JOIN edge_table ON(edge = id);
```

![No arrows](https://github.com/cvvergara/presentations/blob/gh-pages/howto/flipGeometries/flipgeometries2.jpg)

Adding arrows to the lines there is a mismatch on some edges

![Before flipping the geometry](https://github.com/cvvergara/presentations/blob/gh-pages/howto/flipGeometries/flipgeometries3.jpg)

```
CREATE VIEW route_from2To3_2 AS
WITH
dijkstra AS (SELECT * FROM pgr_dijkstra('
    SELECT id, source, target, cost, reverse_cost
        FROM edge_table',
    2, 3, true))
SELECT seq,
    CASE
    WHEN dijkstra.node = edge_table.source
      THEN edge_table.the_geom
      ELSE ST_Reverse(edge_table.the_geom)
    END AS route_geom
FROM dijkstra
   JOIN edge_table ON(edge = id);
```

![After flipping the geometry](https://github.com/cvvergara/presentations/blob/gh-pages/howto/flipGeometries/flipgeometries4.jpg)

Within the same query you can add more information.
```
CREATE VIEW route_from2To3_3 AS
WITH
dijkstra AS (SELECT * FROM pgr_dijkstra('
    SELECT id, source, target, cost, reverse_cost
        FROM edge_table',
    2, 3, true))
SELECT seq, id AS name, -- additional information
    CASE
    WHEN dijkstra.node = edge_table.source
      THEN edge_table.the_geom
      ELSE ST_Reverse(edge_table.the_geom)
    END AS route_geom
FROM dijkstra
   JOIN edge_table ON(edge = id);
```
![After flipping the geometry](https://github.com/cvvergara/presentations/blob/gh-pages/howto/flipGeometries/flipgeometries5.jpg)
