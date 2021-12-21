| Hive Version   |   Compatibility Notes    |
|----------|:-------------|
|Hive 2.3+ | <ul><li>[Use Spatial Framework v2.0+](https://github.com/Esri/spatial-framework-for-hadoop/issues/130)</li><li>[ST_Bin: decimal bin size](../pull/164)</li></ul> |
|Hive 2.{0,1,2} | <ul><li>[Use Spatial Framework v1.1+](https://github.com/Esri/spatial-framework-for-hadoop/releases)</li><li>Expected to work - no known issues</li></ul> |
|Hive 1.x |  <ul><li>[Use Spatial Framework v1.1+](https://github.com/Esri/spatial-framework-for-hadoop/releases)</li><li>Expected to work - no known issues</li></ul> |

Hive v0 is deprecated; historical compatibility notes are retained here.

| Hive Version   |   Historical Notes   |
|----------|:-------------|
|Hive 0.14 | <ul><li>[Use Spatial Framework v1.1+](https://github.com/Esri/spatial-framework-for-hadoop/releases)</li><li>Unexpected results with `ST_X` and `ST_Y`: `hive.cache.expr.evaluation = false` (see [GIS Tools 23](https://github.com/Esri/gis-tools-for-hadoop/issues/23))</li></ul>|
|Hive 0.13.1 | <ul><li>[Use Spatial Framework v1.1+](https://github.com/Esri/spatial-framework-for-hadoop/releases)</li><li>To use `ST_GeomFromGeoJson` and `ST_Intersects`: `hive.cache.expr.evaluation = false` (see [Issue 77](https://github.com/Esri/spatial-framework-for-hadoop/issues/77)) </li></ul> | 
|Hive 0.13 |   <ul><li>[Use Spatial Framework v1.1+](https://github.com/Esri/spatial-framework-for-hadoop/releases)</li><li>To use `ST_GeomFromGeoJson` and `ST_Intersects`: `hive.cache.expr.evaluation = false` (see [Issue 77](https://github.com/Esri/spatial-framework-for-hadoop/issues/77)) </li></ul>| 
|Hive 0.12 |   <ul><li>[HIVE-6670](https://github.com/Esri/gis-tools-for-hadoop/issues/9): Copy JAR files to $HIVE_HOME/lib</li><li>To use `ST_GeomFromGeoJson` and `ST_Intersects`: `hive.cache.expr.evaluation = false` (see [Issue 77](https://github.com/Esri/spatial-framework-for-hadoop/issues/77)) </li></ul> | 
|Hive 0.11 |   <ul><li>[HIVE-6670](https://github.com/Esri/gis-tools-for-hadoop/issues/9): Copy JAR files to $HIVE_HOME/lib</li><li>If building from source, build with `-Phive-.12`</li><li>Maintainers no longer test with Hive-0.11</li></ul> | 
|Hive 0.10 |  <ul><li>obsolete</li><li>[Use Spatial Framework v1.2-](https://github.com/Esri/spatial-framework-for-hadoop/releases), not v2.0+</li><li>If building from source, build with `-Phive-.12`</li></ul>| 
|Hive 0.9 |  <ul><li>obsolete</li><li>Required patch for[ HIVE-2736](https://issues.apache.org/jira/browse/HIVE-2736)</li><li>[Use Spatial Framework v1.1-](https://github.com/Esri/spatial-framework-for-hadoop/releases), not v1.2+</li></ul> | 
