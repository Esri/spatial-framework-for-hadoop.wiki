The Hive [UDF's](https://github.com/Esri/spatial-framework-for-hadoop/wiki/UDF-Documentation) are modeled after existing implementations of [ST_Geometry](http://resources.arcgis.com/en/help/main/10.1/index.html#/A_quick_tour_of_SQL_functions_used_with_ST_Geometry/006z0000003n000000/).  Listed below are some differences from the SQL-based implementations.

### Additional ST_Geometry Functions in Hive

* **ST_GeomFromJSON** - Create a geometry from Esri JSON
* **ST_AsJSON** - Return Esri JSON representation of geometry
* **ST_GeomFromGeoJSON** - Create a geometry from [GeoJSON](http://www.geojson.org/)
* **ST_AsGeoJSON** - Return GeoJSON representation of geometry (requires geometry-api-java version 1.1)
* **ST_PointZ** - constructor for 3D points from direct position
* **ST_SetSRID** - set the spatial-reference ID, for a geometry constructed without it
* **ST_GeodesicLengthWGS84** - geodesic length in meters rather than in angles
* **ST_Bin**, **ST_BinEnvelope** - aggregate into regular grid

### ST_Geometry Functions with Different Behavior

* **Overloaded constructors** -
  These overloaded constructors differ from other ST_Geometry implementations in how the caller can specify the spatial-reference ID.  Default SRID is plane, when the SRID is not specified.

  - _Hive_: does not accept SRID in second argument - wrap with ST_SetSRID or use ST_GeomFromText;
  - _PostgreSQL_: SRID in second argument is optional;
  - _Oracle_: SRID in second argument is required.  

    Applies To:
        - ST_Point - ST_LineString - ST_Polygon - ST_MultiPoint - ST_MultiLineString - ST_MultiPolygon

* **ST_PointN** - Return type varies in the case of index out of range -
_Hive_: null;
_PostgreSQL_: empty;
_Oracle_: out-of-band value.
* **ST_AsText** - The OGC WKT standard dictates that a MultiPoint is represented as "MULTIPOINT ((1 2),(3 4))"; however some existing WKT parsers accept only "MULTIPOINT (1 2, 3 4)". ST_AsText outputs the former, compliant format, with the nested parentheses.
* **ST_Envelope** - In the case of a point or a vertical or horizontal line, ST_Envelope may either apply a tolerance or return an empty envelope.
* **ST_Intersection** - In the case where the two geometries intersect in a lower dimension, ST_Intersection may drop the lower-dimension intersections, or output a closed linestring.
ST_Intersection(ST_Polygon(2,0, 3,1, 2,1), ST_Polygon(1,1, 4,1, 4,4, 1,4))) -- MULTIPOLYGON EMPTY or LINESTRING (2 1, 3 1, 2 1)
* **ST_Union** - may drop lower-dimension members of the union
ST_Union(ST_LineString(2,3, 4,5), ST_Point(1,1)) -- MULTILINESTRING ((2 3, 4 5))
* **ST_SymmetricDiff** - Hive-spatial follows the naming in the Esri implemention of ST_Geometry.  For the OGC naming, use an alias:  create temporary function ST_SymDifference as 'com.esri.hadoop.hive.ST_SymmetricDiff';

### ST_Geometry Functions Not Supported in Hive
#### (but may be in some SQL implementations)

* **ST_GeomCollection**, **ST_GeomFromText**, **ST_NumGeometries**, **ST_GeometryN** - collection of varying geometry types is not supported; hive supports arrays
* **ST_Geometry** - no constructor of this name - use one of the other constructors, e.g. ST_GeomFromText
* **ST_Curve**, **ST_Surface**, **ST_MultiCurve**, **ST_MultiSurface** - Curve and Surface constructors not supported
* **ST_PointOnSurface** - ST_PointOnSurface is not supported on Hive
* **ST_GeoSize** - ST_GeoSize is not supported on Hive
* **ST_Transform** - ST_Transform is not supported on Hive
* **ST_Equalsrs** - ST_Equalsrs is not supported on Hive
