---
description: Complex type handling in Apache Pinot.
---

# Complex Type (Array, Map) Handling

Commonly, ingested data has a complex structure. For example, Avro schemas have [records](https://avro.apache.org/docs/current/specification/_print/#schema-record) and [arrays](https://avro.apache.org/docs/current/specification/_print/#arrays) while JSON supports [objects](https://json-schema.org/understanding-json-schema/reference/object.html) and [arrays](https://json-schema.org/understanding-json-schema/reference/array.html).

Apache Pinot's data model supports primitive data types (including int, long, float, double, BigDecimal, string, bytes), and limited multi-value types, such as an array of primitive types. Simple data types allow Pinot to build fast indexing structures for good query performance, but does require some handling of the complex structures.

There are three options for complex type handling:

* Convert the complex-type data into a JSON string and then build a JSON index.
* Use `OPEN_STRUCT` when an object column should stay in one field, but frequently queried keys need columnar storage and secondary indexes.
* Use the built-in complex-type handling rules in the ingestion configuration.

On this page, we'll show how to handle these complex-type structures with each of these three approaches. We will process some example data, consisting of the field `group` from the [Meetup events Quickstart example](https://github.com/apache/pinot/tree/master/pinot-tools/src/main/resources/examples/stream/meetupRsvp).

This object has two child fields and the child `group` is a nested array with elements of object type.

![Example JSON data](../../../.gitbook/assets/complex-type-example-data.png)

## JSON indexing

Apache Pinot provides a powerful [JSON index](../../../build-with-pinot/indexing/json-index.md) to accelerate the value lookup and filtering for the column. To convert an object `group` with complex type to JSON, add the following to your table configuration.

{% code title="json_meetupRsvp_realtime_table_config.json" %}
```javascript
{
    "ingestionConfig":{
      "transformConfigs": [
        {
          "columnName": "group_json",
          "transformFunction": "jsonFormat(\"group\")"
        }
      ],
    },
    ...
    "tableIndexConfig": {
    "loadMode": "MMAP",
    "noDictionaryColumns": [
      "group_json"
    ],
    "jsonIndexColumns": [
      "group_json"
    ]
  },

}
```
{% endcode %}

The config `transformConfigs` transforms the object `group` to a JSON string `group_json`, which then creates the JSON indexing with configuration `jsonIndexColumns`. To read the full spec, see [meetupRsvpJson\_realtime\_table\_config.json](https://github.com/apache/pinot/blob/master/pinot-tools/src/main/resources/examples/stream/meetupRsvpJson/meetupRsvpJson_realtime_table_config.json).

Also, note that `group` is a reserved keyword in SQL and therefore needs to be quoted in `transformFunction`.

{% hint style="info" %}
The `columnName` can't use the same name as any of the fields in the source JSON data, for example, if our source data contains the field `group` and we want to transform the data in that field before persisting it, the destination column name would need to be something different, like `group_json`.
{% endhint %}

{% hint style="info" %}
Note that you do _not_ need to worry about the `maxLength` of the field `group_json` on the schema, because `"JSON"` data type does not have a `maxLength` and will not be truncated. This is true even though `"JSON"` is stored as a string internally.
{% endhint %}

The schema will look like this:

{% code title="json_meetupRsvp_realtime_table_schema.json" %}
```javascript
{
  {
      "name": "group_json",
      "dataType": "JSON",
    }
    ...
}
```
{% endcode %}

For the full specification, see [json\_meetupRsvp\_schema.json](https://github.com/apache/pinot/blob/master/pinot-tools/src/main/resources/examples/stream/meetupRsvpJson/meetupRsvpJson_schema.json).

With this, you can start to query the nested fields under `group`. For more details about the supported JSON function, see [guide](../../../build-with-pinot/indexing/json-index.md)).

## OPEN_STRUCT storage and per-key indexes

Use `OPEN_STRUCT` when your source field is an object or map whose key set evolves over time, but you still want Pinot to store the most important keys as standard columns.

Pinot stores an `OPEN_STRUCT` column in two tiers:

* Dense keys become materialized child columns named `<column>$<key>`.
* Remaining keys are packed into one sparse JSON column named `<column>$__sparse__`.

Pinot decides which keys are dense in this order:

* Keys listed in `denseKeys` are always materialized.
* Other keys are materialized when their fill rate is at least `denseKeyMinFillRate` (default `0.5`).
* If more keys qualify than `maxDenseKeys` allows, Pinot keeps the highest-fill-rate keys as dense and writes the rest to the sparse JSON column.

Dense keys reuse Pinot's standard column infrastructure, so each materialized key gets a forward index and can also use vetted per-key settings for dictionary, inverted, range, and bloom-filter behavior through `valueFieldConfigs`. If you do not configure a dense key explicitly, Pinot defaults to dictionary encoding plus an inverted index for that key.

For a materialized key configured with `"encodingType": "RAW"`, add `"dictionary": {}` under its `indexes` to enable a dictionary without also enabling an inverted index. This supports a range index on that key while keeping the per-key config consistent with ordinary columns.

After changing a materialized key's index settings, reload the affected segments to apply them, as you would for an ordinary column. Reloading does not change which keys are dense: that choice is made when each segment is built.

### Define the schema

Declare the object column as `OPEN_STRUCT`. `childFieldSpecs` is optional, but it is useful when some keys should always keep a specific type:

```json
{
  "complexFieldSpecs": [
    {
      "name": "attributes",
      "dataType": "OPEN_STRUCT",
      "fieldType": "COMPLEX",
      "childFieldSpecs": {
        "customerId": {
          "name": "customerId",
          "dataType": "STRING",
          "fieldType": "DIMENSION"
        },
        "country": {
          "name": "country",
          "dataType": "STRING",
          "fieldType": "DIMENSION"
        }
      }
    }
  ]
}
```

### Configure dense keys and per-key indexes

Add an `open_struct` entry to the field's `indexes` object in `fieldConfigList`:

```json
{
  "fieldConfigList": [
    {
      "name": "attributes",
      "indexes": {
        "open_struct": {
          "denseKeys": ["customerId", "country"],
          "ignoredKeys": ["debug", "internalTrace"],
          "denseKeyMinFillRate": 0.5,
          "maxDenseKeys": 32,
          "sparseJsonIndex": true,
          "valueFieldConfigs": [
            {
              "name": "customerId",
              "indexes": {
                "inverted": {}
              }
            },
            {
              "name": "country",
              "indexes": {
                "bloom": {}
              }
            }
          ]
        }
      }
    }
  ]
}
```

Use `ignoredKeys` for object keys that Pinot should discard during ingestion. An ignored key is not materialized as a dense child column, is not written to the sparse column, and cannot be queried. Ignored keys must not also appear in `denseKeys`, `valueFieldConfigs`, or the schema's `childFieldSpecs`.

To expose paths from nested objects during ingestion, set `maxNestedKeyDepth` in `open_struct`. The default `1` keeps each nested object as one value; `2` also exposes paths such as `device.os` from `{"device":{"os":"ios"}}`. Query that path as `attributes['device.os']`. The container key `attributes['device']` still returns the whole object as JSON text. Nested container keys are not automatically selected as dense keys unless listed in `denseKeys`.

### Query OPEN_STRUCT keys

Access a key with the item operator. The same syntax works in projections, filters, and aggregations:

```sql
SELECT
  attributes['customerId'],
  MIN(attributes['customerId']),
  MAX(attributes['customerId']),
  DISTINCTCOUNT(attributes['customerId'])
FROM events
WHERE attributes['country'] IN ('US', 'CA')
GROUP BY attributes['customerId']
```

The multi-stage engine also supports `OPEN_STRUCT`. Use a literal key on a column reference, such as `attributes['customerId']`. A key supplied by another column or a lookup on a computed object, such as a `CASE` result, is not supported. Selecting the whole column returns the object as JSON text.

On builds that include [Apache Pinot #20606](https://github.com/apache/pinot/pull/20606), multi-stage queries can pass the whole `OPEN_STRUCT` column directly to [`JSON_EXTRACT_SCALAR`](../../../functions/json/jsonextractscalar.md), for example `JSON_EXTRACT_SCALAR(attributes, '$.device.os', 'STRING', 'unknown')`. The standard function works in both leaf and later stages. The `_FAST`, `_FIRST_MATCH`, and `_FORY` variants still require leaf execution. A plain `MAP` column is not accepted as the JSON document.

In multi-stage queries, the key's declaration in `childFieldSpecs` determines its SQL type. Undeclared keys are exposed as `VARCHAR`, even if a segment stores them as numbers. For example, ordering an undeclared key whose values are `2` and `10` sorts `'10'` before `'2'`. Declare a numeric child field, or explicitly cast the key, when you need numeric ordering or aggregation.

For a materialized key, Pinot reads the generated child column and can use its dictionary, inverted, range, or other configured index. Per-key index filtering supports equality and inequality, `IN`, `NOT IN`, ranges, `IS NULL`, and `IS NOT NULL`. `EXPLAIN PLAN` reports `delegateTo:per_key_index` when the filter uses this path.

Keys stored in the shared sparse column are also available through the item operator. Pinot exposes each sparse key as a virtual typed data source, so projections, filters, grouping, and aggregations use the same SQL syntax as dense keys. Sparse keys use scan-based execution by default. Set `sparseJsonIndex` to `true` to build a JSON index over the sparse column; Pinot can use it for compatible string-key equality and `IN` predicates, while other predicates continue to scan the virtual data source.

In immutable segments that store nested objects directly in sparse JSON, such as externally backed Parquet `VARIANT` data, `attributes['device.os']` can follow the nested object even without ingestion-time flattening. A literal `device.os` key wins over the nested path. Pinot follows object fields only: it does not index into arrays or parse JSON stored as text. Consuming segments still require ingestion-time flattening to expose nested paths.

You can instead configure the sparse blob with `sparseFieldConfig` inside `open_struct`. For example, `"sparseFieldConfig": {"name": "attributes$__sparse__", "indexes": {"json": {}}}` builds the same JSON index as `"sparseJsonIndex": true`. The blob remains raw-encoded even if its field config requests a dictionary. See the [table reference](../../../reference/configuration-reference/table.md#open_struct-index) for the complete config surface.

Keys with array values can be stored and queried as multi-value keys. A declared child field controls its type and single- or multi-value shape; for an undeclared key, Pinot infers the shape and element type from ingested values. You can also select the whole `OPEN_STRUCT` column (including through `SELECT *`); Pinot reconstructs it as a JSON document from dense and sparse keys.

In a whole-object result, top-level keys declared as `BOOLEAN` render as JSON `true` or `false`, including elements of multi-value keys, rather than the stored integers `0` and `1`. Older segments whose materialized child is still typed `INT` can continue to return numbers for that key. Nested objects retain their original JSON types.

New segments record the inferred type of undeclared sparse keys, so a key keeps its type whether it is dense or sparse in that segment. Older segments without this type metadata continue to expose undeclared sparse keys as `STRING`; rebuild those segments if you need their inferred types preserved.

For typed sparse keys with numeric storage, Pinot uses the same conversion as the dense tier. If conversion rejects the value, Pinot treats the key as absent rather than substituting a number. For a multi-value key, an empty array or a rejected element makes the whole key absent for that row.

A key that is absent from a document returns its type's default null value and is marked null when null handling is enabled. The same rule applies when a key is absent from an entire segment: Pinot uses the key's declared type and `defaultNullValue` from `childFieldSpecs`, or a single-value `STRING` field with the standard default when the key is undeclared. With null handling enabled, the lookup returns `NULL`, `IS NULL` matches every document, and value predicates do not match nulls. With null handling disabled, projections and predicates see the configured or type-specific default value instead. For example, if an absent declared `STRING` key has `"defaultNullValue": "N/A"`, `attributes['key'] = 'N/A'` matches every document in that segment.

On builds that include [Apache Pinot #20605](https://github.com/apache/pinot/pull/20605), a numeric cast such as `CAST(attributes['customerId'] AS INT)` uses the numeric type's default null value for an absent undeclared key when null handling is disabled. Pinot does not try to parse the missing string placeholder as a number. A declared default is still converted to the target type; with null handling enabled, the missing key remains `NULL`.

Notes:

* `OPEN_STRUCT` is a field-level index for single-value `OPEN_STRUCT` columns.
* Pinot can still ingest keys that are not listed in `childFieldSpecs`; it infers a stored type from observed values when possible.
* Changes to `ignoredKeys` affect only newly ingested data. Existing sealed segments retain values ingested under the earlier configuration.
* When any schema field uses `OPEN_STRUCT`, `$` becomes a reserved character in schema column names because Pinot uses it in generated child-column names.
* Use the [schema reference](../../../reference/configuration-reference/schema.md) for the exact schema JSON and the [table reference](../../../reference/configuration-reference/table.md) for the full `open_struct` config surface.

## Flatten and unnest with ingestion configurations

Though JSON indexing is a handy way to process the complex types, there are some limitations:

* It’s not performant to group by or order by a JSON field, because `JSON_EXTRACT_SCALAR` is needed to extract the values in the GROUP BY and ORDER BY clauses, which invokes the function evaluation.
* It does not work with Pinot's [multi-value column functions](../../../functions/aggregation/README.md#multi-value-column-functions) such as `DISTINCTCOUNTMV`.

Alternatively, from Pinot 0.8, you can use the complex-type handling in ingestion configurations to flatten and unnest the complex structure and convert them into primitive types. Then you can reduce the complex-type data into a flattened Pinot table, and query it via SQL. With the built-in processing rules, you do not need to write ETL jobs in another compute framework such as Flink or Spark.

To process this complex type, you can add the configuration `complexTypeConfig` to the `ingestionConfig`. For example:

{% code title="complexTypeHandling_meetupRsvp_realtime_table_config.json" %}
```javascript
{
  "ingestionConfig": {    
    "complexTypeConfig": {
      "delimiter": ".",
      "fieldsToUnnest": ["group.group_topics"],
      "collectionNotUnnestedToJson": "NON_PRIMITIVE"
    }
  }
}
```
{% endcode %}

With the `complexTypeConfig` , all the map objects will be flattened to direct fields automatically. And with `unnestFields` , a record with the nested collection will unnest into multiple records. For instance, the example at the beginning will transform into two rows with this configuration example.

![Flattened/unnested data](../../../.gitbook/assets/complex-type-flattened.png)

Note that:

* The nested field `group_id` under `group` is flattened to `group.group_id`. The default value of the delimiter is `.` You can choose another delimiter by specifying the configuration `delimiter` under `complexTypeConfig`. This flattening rule also applies to maps in the collections to be unnested.
* The nested array `group_topics` under `group` is unnested into the top-level, and converts the output to a collection of two rows. Note the handling of the nested field within `group_topics`, and the eventual top-level field of `group.group_topics.urlkey`. All the collections to unnest shall be included in the configuration `fieldsToUnnest`.
* Collections not specified in `fieldsToUnnest`will be serialized into JSON string, except for the array of primitive values, which will be ingested as a multi-value column by default. The behavior is defined by the `collectionNotUnnestedToJson` config, which takes the following values:
  * `NON_PRIMITIVE`- Converts the array to a multi-value column. _(default)_
  * `ALL`- Converts the array of primitive values to JSON string.
  * `NONE`- Does not do any conversion.

On builds that include [Apache Pinot #20626](https://github.com/apache/pinot/pull/20626), Pinot reads the matching source fields during streaming ingestion and file-based segment generation. With delimiter `_`, a flat field named `order_id` keeps its name, and `{"ship_to": {"city": "Paris"}}` supplies `ship_to_city`. If `prefixesToRename` maps `input` to `order`, `inputId` supplies `orderId`. Pinot renames each field at most once. If both the original and renamed fields have values, the row fails or is marked incomplete when `continueOnError` is enabled.

Avoid names that collide after flattening. For example, with delimiter `_`, both `{"a": {"b_c": 1}}` and `{"a_b": {"c": 2}}` produce `a_b_c` if present in the same record. In this case Pinot keeps the value from the shorter key (`a`), so `a_b_c` is `1`.

You can find the full specifications of the table config [here](https://github.com/apache/pinot/blob/master/pinot-tools/src/main/resources/examples/stream/meetupRsvpComplexType/meetupRsvpComplexType_realtime_table_config.json) and the table schema [here](https://github.com/apache/pinot/blob/master/pinot-tools/src/main/resources/examples/stream/meetupRsvpComplexType/meetupRsvpComplexType_schema.json).

You can then query the table with primitive values using the following SQL query:

```sql
SELECT "group.group_topics.urlkey", 
       "group.group_topics.topic_name", 
       "group.group_id" 
FROM meetupRsvp
LIMIT 10
```

{% hint style="info" %}
`.` is a reserved character in SQL, so you need to quote the flattened columns in the query.
{% endhint %}

### Infer the Pinot schema from the Avro schema and JSON data

When there are complex structures, it can be challenging and tedious to figure out the Pinot schema manually. To help with schema inference, Pinot provides utility tools to take the Avro schema or JSON data as input and output the inferred Pinot schema.

To infer the Pinot schema from Avro schema, you can use a command like this:

```bash
bin/pinot-admin.sh AvroSchemaToPinotSchema \
  -timeColumnName fields.hoursSinceEpoch \
  -avroSchemaFile /tmp/test.avsc \
  -pinotSchemaName myTable \
  -outputDir /tmp/test \
  -fieldsToUnnest entries
```

Note you can input configurations like `fieldsToUnnest` similar to the ones in `complexTypeConfig`. And this will simulate the complex-type handling rules on the Avro schema and output the Pinot schema in the file specified in `outputDir`.

Similarly, you can use the command like the following to infer the Pinot schema from a file of JSON objects.

```bash
bin/pinot-admin.sh JsonToPinotSchema \
  -timeColumnName hoursSinceEpoch \
  -jsonFile /tmp/test.json \
  -pinotSchemaName myTable \
  -outputDir /tmp/test \
  -fieldsToUnnest payload.commits
```

You can check out an example of this run in this [PR](https://github.com/apache/pinot/pull/6930).
