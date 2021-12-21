# Spatial Framework for Hadoop

The Spatial Framework for Hadoop provides utilties for spatial data processing in Hadoop.

### What is in the framework?

* [[JSON Utilities]] - Utilities for interacting with JSON exported from ArcGIS
 * [[JSON Data Formats|JSON Formats]] - Overview of the two supported JSON formats
* [[Hive Spatial]] - User-Defined Functions and SerDes for spatial analysis in Hive and SparkSQL
 * [[Hive JSON Serde]]
 * [[UDF Documentation]] - List of available UDFs
   * [[Constructors|UDF Constructors]]
    * [[Relationship Tests|UDF Relationships]]
    * [[Operations|UDF Operations]]
    * [[Accessors|UDF Accessors]]

### What else should I know about?

* [Compatibility Issues with Hive and ST_Geometry](https://github.com/Esri/spatial-framework-for-hadoop/wiki/ST_Geometry-for-Hive-Compatibility-with-Hive-Versions) - Workarounds and patches
* [[ST_Geometry: Hive vs. SQL | ST_Geometry in Hive versus SQL]] - The differences in Hive and SQL when using ST_Geometry

### What other projects are in this toolkit?
* [Esri Geometry API](https://github.com/Esri/geometry-api-java) - Enables spatial data processing in 3rd-party data-processing solutions
* [Geoprocessing Tools](https://github.com/Esri/geoprocessing-tools-for-hadoop) - ArcGIS Geoprocessing tools for Hadoop
* [GIS Tools for Hadoop](https://github.com/Esri/gis-tools-for-hadoop) - GIS tools that leverage the Spatial Framework for Hadoop



### Where can I see this in action?

* [GIS Tools for Hadoop](https://github.com/Esri/gis-tools-for-hadoop)
 * [Samples](https://github.com/Esri/gis-tools-for-hadoop/tree/master/samples)
