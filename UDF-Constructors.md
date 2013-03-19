# Constructors


## ST_AsJson
  **Overloads:**
* **`ST_AsJson(geometry)`** *return json representation of geometry*
  
**Example:**
```sql
SELECT ST_AsJson(st_point(1.0, 2.0)) from onerow; -- {"x":1.0,"y":2.0}
SELECT ST_AsJson(ST_SetSRID(ST_Point(1, 1), 4326)) from onerow; -- {"x":1.0,"y":1.0,"spatialReference":{"wkid":4326}}
```

## ST_AsText
  **Overloads:**
* **`ST_AsText(geometry)`** *return Well-Known Text (WKT) representation of geometry*
  
**Example:**
```sql
SELECT ST_AsText(ST_Point(1, 2)) FROM onerow; // POINT (1 2)
```
  
**OGC Compliance Notes :**
```
The OGC WKT standard dictates that a MultiPoint is represented as "MULTIPOINT ((1 2),(3 4))",
however some existing WKT parsers only accept "MULTIPOINT (1 2, 3 4)".  ST_AsText will print
the latter.
```

## ST_GeomCollection
  **Overloads:**
* **`ST_GeomCollection(wkt)`** *construct a multi-part ST_Geometry from OGC well-known text*
  
**Example:**
```sql
> SELECT ST_GeomCollection('multipoint ((1 0), (2 3))') FROM src LIMIT 1;  -- constructs ST_MultiPoint
```
  
**OGC Compliance Notes :**
```
ST_GeomCollection on Hive does not support collections - only multi-part geometries.
ST_GeomCollection('POINT(1 1), LINESTRING(2 0,3 0)') -- not supported
```

## ST_GeomFromGeoJson
  **Overloads:**
* **`ST_GeomFromGeoJson(json)`** *construct an ST_Geometry from GeoJson*
  
**Example:**
```sql
> SELECT ST_GeomFromGeoJson('{"geometry":{"type":"Point", "coordinates":[1.2, 2.4]}}') FROM src LIMIT 1;  -- constructs ST_Point
> SELECT ST_GeomFromGeoJson('{"geometry":{"type":"LineString", "coordinates":[[1,2], [3,4]]}}') FROM src LIMIT 1;  -- constructs ST_Linestring
```

## ST_GeomFromJson
  **Overloads:**
* **`ST_GeomFromJson(json)`** *construct an ST_Geometry from Esri JSON*
  
**Example:**
```sql
> SELECT ST_GeomFromJson('{"x":0.0,"y":0.0}') FROM src LIMIT 1;  -- constructs ST_Point
```

## ST_GeomFromText
  **Overloads:**
* **`ST_GeomFromText(wkt)`** *construct an ST_Geometry from OGC well-known text*
  
**Example:**
```sql
> SELECT ST_GeomFromText('linestring (1 0, 2 3)') FROM src LIMIT 1;  -- constructs ST_Linestring
> SELECT ST_GeomFromText('multipoint ((1 0), (2 3))') FROM src LIMIT 1;  -- constructs ST_MultiPoint
```

## ST_GeometryType
  **Overloads:**
* **`ST_GeometryType(geometry)`** *return type of geometry*
  
**Example:**
```sql
> SELECT ST_GeometryType(ST_Point(1.5, 2.5)) FROM src LIMIT 1;  -- ST_Point
> SELECT ST_GeometryType(ST_LineString(1.5,2.5, 3.0,2.2)) FROM src LIMIT 1;  -- ST_LineString
> SELECT ST_GeometryType(ST_Polygon(2,0, 2,3, 3,0)) FROM src LIMIT 1;  -- ST_Polygon
```

## ST_LineString
  **Overloads:**
* **`ST_LineString(x, y, [x, y]*)`** *constructor for 2D line string*
* **`ST_LineString('linestring( ... )')`** *constructor for 2D line string*
  
**Example:**
```sql
SELECT ST_LineString(1, 1, 2, 2, 3, 3) from src LIMIT 1;
SELECT ST_LineString('linestring(1 1, 2 2, 3 3)') from src LIMIT 1;
```

## ST_MultiLineString
  **Overloads:**
* **`ST_MultiLineString(array(x1, y1, x2, y2, ... ), array(x1, y1, x2, y2, ... ), ... )`** *constructor for 2D multi line string*
* **`ST_MultiLineString('multilinestring( ... )')`** *constructor for 2D multi line string*
  
**Example:**
```sql
SELECT ST_MultiLineString(array(1, 1, 2, 2), array(10, 10, 20, 20)) from src LIMIT 1;
SELECT ST_MultiLineString('multilinestring ((1 1, 2 2), (10 10, 20 20))', 0) from src LIMIT 1;
```

## ST_MultiPoint
  **Overloads:**
* **`ST_MultiPoint(x1, y1, x2, y2, x3, y3)`** *constructor for 2D multipoint*
* **`ST_MultiPoint('multipoint( ... )')`** *constructor for 2D multipoint*
  
**Example:**
```sql
SELECT ST_MultiPoint(1, 1, 2, 2, 3, 3) from src LIMIT 1; -- multipoint with 3 points
SELECT ST_MultiPoint('MULTIPOINT ((10 40), (40 30))') from src LIMIT 1; -- multipoint of 2 points
```

## ST_MultiPolygon
  **Overloads:**
* **`ST_MultiPolygon(array(x1, y1, x2, y2, ... ), array(x1, y1, x2, y2, ... ), ... )`** *constructor for 2D multi polygon*
* **`ST_MultiPolygon('multipolygon ( ... )')`** *constructor for 2D multi polygon*
  
**Example:**
```sql
SELECT ST_MultiPolygon(array(1, 1, 1, 2, 2, 2, 2, 1), array(3, 3, 3, 4, 4, 4, 4, 3)) from src LIMIT 1;
SELECT ST_MultiPolygon('multipolygon (((0 0, 0 1, 1 0, 0 0)), ((2 2, 2 3, 3 2, 2 2)))') from src LIMIT 1;
```

## ST_Point
  **Overloads:**
* **`ST_Point(x, y)`** *constructor for 2D point*
* **`ST_Point('point (x y)')`** *constructor for 2D point*
  
**Example:**
```sql
SELECT ST_Point(longitude, latitude) from src LIMIT 1;
SELECT ST_Point('point (0 0)') from src LIMIT 1;
```

## ST_PointZ
  **Overloads:**
* **`ST_PointZ(x, y, z)`** *constructor for 3D point*
  
**Example:**
```sql
SELECT ST_PointZ(longitude, latitude, elevation) from src LIMIT 1;
```

## ST_Polygon
  **Overloads:**
* **`ST_Polygon(x, y, [x, y]*)`** *constructor for 2D polygon*
* **`ST_Polygon('polygon( ... )')`** *constructor for 2D polygon*
  
**Example:**
```sql
SELECT ST_Polygon(1, 1, 1, 4, 4, 4, 4, 1) from src LIMIT 1;  -- creates a rectangle
SELECT ST_Polygon('polygon ((1 1, 4 1, 1 4))') from src LIMIT 1;  -- creates a triangle
```

## ST_SRID
  **Overloads:**
* **`ST_SRID(<ST_Geometry>)`** *get the Spatial Reference ID of the geometry*
  
**Example:**
```sql
> SELECT ST_SRID(ST_Point(1.5, 2.5)) FROM src LIMIT 1;
-- returns SRID
```

## ST_SetSRID
  **Overloads:**
* **`ST_SetSRID(<ST_Geometry>, SRID)`** *set the Spatial Reference ID of the geometry*
  
**Example:**
```sql
> SELECT ST_SetSRID(ST_SetSRID(ST_Point(1.5, 2.5), 4326)) FROM src LIMIT 1;
-- create a point and then set its SRID to 4326
```

## ST_Union
  **Overloads:**
* **`ST_Union(ST_Geometry, ST_Geometry, ...)`** *returns an ST_Geometry as the union of the supplied ST_Geometries*
Example: SELECT ST_AsText(ST_Union(ST_Polygon(1, 1, 1, 4, 4, 4, 4, 1), ST_Polygon(4, 1, 4, 4, 4, 8, 8, 1))) FROM onerow;
MULTIPOLYGON (((4 1, 8 1, 4 8, 4 4, 1 4, 1 1, 4 1)))
