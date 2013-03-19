The Hive spatial component of this spatial framework primarily adds geometric [[user-defined functions|UDF Documentation]] (UDFs) to Hive.  These UDFs are built on top of the [Esri Geometry API](https://github.com/Esri/geometry-api-java) and are modeled on ST_Geometry.  

```sql
SELECT counties.name, count(*) cnt FROM counties
JOIN earthquakes
WHERE ST_Contains(counties.boundaryshape, ST_Point(earthquakes.longitude, earthquakes.latitude))
GROUP BY counties.name
ORDER BY cnt desc;
```

Additionally, there is a [[JSON SerDe|Hive JSON Serde]] (Serializer/Deserializer) that allows ArcGIS produced JSON to be mapped as rows and columns in a Hive table schema definition.

```sql
CREATE EXTERNAL TABLE IF NOT EXISTS counties (Name string, BoundaryShape binary)                                         
ROW FORMAT SERDE 'com.esri.hadoop.hive.serde.JsonSerde'              
STORED AS INPUTFORMAT 'com.esri.json.hadoop.EnclosedJsonInputFormat'
OUTPUTFORMAT 'org.apache.hadoop.hive.ql.io.HiveIgnoreKeyTextOutputFormat'
```
