---
description: This page talks about support for text search in Pinot.
---

# Text search support

## Immutable Lucene index compatibility

New immutable Lucene TEXT indexes prebuild Lucene-to-Pinot document-ID mappings from numeric doc values during creation. Verified identity mappings are omitted and persisted as `Skip`; reordered mappings are packaged with the index. This avoids rebuilding those mappings at load time. Existing legacy indexes retain the stored-field fallback.

The document-ID mapping format requires Pinot **1.4.0 or later readers**. The underlying Lucene index format has separate limits; see the [Lucene 10.6 upgrade notes](../../operate-pinot/upgrade-notes.md#lucene-106-upgrade) before distributing newly built or rebuilt TEXT indexes during an upgrade or rollback.

`docIdTranslatorMode=Default` still retains mappings for load-time and reused-mutable cases, but freshly built immutable indexes drop verified identity mappings. `TryOptimize` also drops verified identity mappings when reusing mutable indexes. `Skip` uses Lucene document IDs without constructing or verifying a mapping; it is not a general compatibility workaround.

{% hint style="info" %}
This text index method is recommended over the experimental [native text index](native-text-index.md).

Click to skip the background info and go straight to the procedure [to enable a per-column text index](#enable-a-per-column-text-index).
{% endhint %}

## Why do we need text search?

Pinot supports super-fast query processing through its indexes on non-BLOB like columns. Queries with exact match filters are run efficiently through a combination of dictionary encoding, inverted index, and sorted index.

This is useful for a query like the following, which looks for exact matches on two columns of type STRING and INT respectively:

```sql
SELECT COUNT(*) 
FROM Foo 
WHERE STRING_COL = 'ABCDCD' 
AND INT_COL > 2000
```

For arbitrary text data that falls into the BLOB/CLOB territory, we need more than exact matches. This often involves using regex, phrase, fuzzy queries on BLOB like data. Text indexes can efficiently perform arbitrary search on STRING columns where each column value is a large BLOB of text using the `TEXT_MATCH` function, like this:

```sql
SELECT COUNT(*) 
FROM Foo 
WHERE TEXT_MATCH (<column_name>, '<search_expression>')
```

where `<column_name>` is the column text index is created on and `<search_expression>` conforms to one of the following:

| **Search Expression Type** | **Example**                                                                                                   |
| -------------------------- | ------------------------------------------------------------------------------------------------------------- |
| Phrase query | TEXT\_MATCH (\<column\_name>, '"distributed system"') |
| Term Query | TEXT\_MATCH (\<column\_name>, 'Java') |
| Boolean Query | TEXT\_MATCH (\<column\_name>, 'Java AND c++') |
| Prefix Query | TEXT\_MATCH (\<column\_name>, 'stream\*') |
| Regex Query | TEXT\_MATCH (\<column\_name>, '/Exception.\*/') |
| Not Query | TEXT_MATCH (&#x3C;column_name>, '**:** NOT c%') NOT TEXT_MATCH (&#x3C;column_name>, 'c%') |

## Current restrictions

Pinot supports text search with the following requirements:

* The column type should be STRING, or stored as STRING (e.g. JSON).

## Sample Datasets

Text search should ideally be used on STRING columns where doing standard filter operations (EQUALITY, RANGE, BETWEEN) doesn't fit the bill because each column value is a reasonably large blob of text.

### Apache Access Log

Consider the following snippet from an Apache access log. Each line in the log consists of arbitrary data (IP addresses, URLs, timestamps, symbols etc) and represents a column value. Data like this is a good candidate for doing text search.

Let's say the following snippet of data is stored in the `ACCESS_LOG_COL` column in a Pinot table.

```log
109.169.248.247 - - [12/Dec/2015:18:25:11 +0100] "GET /administrator/ HTTP/1.1" 200 4263 "-" "Mozilla/5.0 (Windows NT 6.0; rv:34.0) Gecko/20100101 Firefox/34.0" "-
109.169.248.247 - - [12/Dec/2015:18:25:11 +0100] "POST /administrator/index.php HTTP/1.1" 200 4494 "http://almhuette-raith.at/administrator/" "Mozilla/5.0 (Windows NT 6.0; rv:34.0) Gecko/20100101 Firefox/34.0" "-"
46.72.177.4 - - [12/Dec/2015:18:31:08 +0100] "GET /administrator/ HTTP/1.1" 200 4263 "-" "Mozilla/5.0 (Windows NT 6.0; rv:34.0) Gecko/20100101 Firefox/34.0" "-"
46.72.177.4 - - [12/Dec/2015:18:31:08 +0100] "POST /administrator/index.php HTTP/1.1" 200 4494 "http://almhuette-raith.at/administrator/" "Mozilla/5.0 (Windows NT 6.0; rv:34.0) Gecko/20100101 Firefox/34.0" "-"
83.167.113.100 - - [12/Dec/2015:18:31:25 +0100] "GET /administrator/ HTTP/1.1" 200 4263 "-" "Mozilla/5.0 (Windows NT 6.0; rv:34.0) Gecko/20100101 Firefox/34.0" "-"
83.167.113.100 - - [12/Dec/2015:18:31:25 +0100] "POST /administrator/index.php HTTP/1.1" 200 4494 "http://almhuette-raith.at/administrator/" "Mozilla/5.0 (Windows NT 6.0; rv:34.0) Gecko/20100101 Firefox/34.0" "-"
95.29.198.15 - - [12/Dec/2015:18:32:10 +0100] "GET /administrator/ HTTP/1.1" 200 4263 "-" "Mozilla/5.0 (Windows NT 6.0; rv:34.0) Gecko/20100101 Firefox/34.0" "-"
95.29.198.15 - - [12/Dec/2015:18:32:11 +0100] "POST /administrator/index.php HTTP/1.1" 200 4494 "http://almhuette-raith.at/administrator/" "Mozilla/5.0 (Windows NT 6.0; rv:34.0) Gecko/20100101 Firefox/34.0" "-"
109.184.11.34 - - [12/Dec/2015:18:32:56 +0100] "GET /administrator/ HTTP/1.1" 200 4263 "-" "Mozilla/5.0 (Windows NT 6.0; rv:34.0) Gecko/20100101 Firefox/34.0" "-"
109.184.11.34 - - [12/Dec/2015:18:32:56 +0100] "POST /administrator/index.php HTTP/1.1" 200 4494 "http://almhuette-raith.at/administrator/" "Mozilla/5.0 (Windows NT 6.0; rv:34.0) Gecko/20100101 Firefox/34.0" "-"
91.227.29.79 - - [12/Dec/2015:18:33:51 +0100] "GET /administrator/ HTTP/1.1" 200 4263 "-" "Mozilla/5.0 (Windows NT 6.0; rv:34.0) Gecko/20100101 Firefox/34.0" "-"
```

Here are some examples of search queries on this data:

**Count the number of GET requests.**

```sql
SELECT COUNT(*) 
FROM MyTable 
WHERE TEXT_MATCH(ACCESS_LOG_COL, 'GET')
```

**Count the number of POST requests that have administrator in the URL (administrator/index)**

```sql
SELECT COUNT(*) 
FROM MyTable 
WHERE TEXT_MATCH(ACCESS_LOG_COL, 'post AND administrator AND index')
```

**Count the number of POST requests that have a particular URL and handled by Firefox browser**

```sql
SELECT COUNT(*) 
FROM MyTable 
WHERE TEXT_MATCH(ACCESS_LOG_COL, 'post AND administrator AND index AND firefox')
```

### Resume text

Let's consider another example using text from job candidate resumes. Each line in this file represents skill-data from resumes of different candidates.

This data is stored in the `SKILLS_COL` column in a Pinot table. Each line in the input text represents a column value.

```csv
Distributed systems, Java, C++, Go, distributed query engines for analytics and data warehouses, Machine learning, spark, Kubernetes, transaction processing
Java, Python, C++, Machine learning, building and deploying large scale production systems, concurrency, multi-threading, CPU processing
C++, Python, Tensor flow, database kernel, storage, indexing and transaction processing, building large scale systems, Machine learning
Amazon EC2, AWS, hadoop, big data, spark, building high performance scalable systems, building and deploying large scale production systems, concurrency, multi-threading, Java, C++, CPU processing
Distributed systems, database development, columnar query engine, database kernel, storage, indexing and transaction processing, building large scale systems
Distributed systems, Java, realtime streaming systems, Machine learning, spark, Kubernetes, distributed storage, concurrency, multi-threading
CUDA, GPU, Python, Machine learning, database kernel, storage, indexing and transaction processing, building large scale systems
Distributed systems, Java, database engine, cluster management, docker image building and distribution
Kubernetes, cluster management, operating systems, concurrency, multi-threading, apache airflow, Apache Spark,
Apache spark, Java, C++, query processing, transaction processing, distributed storage, concurrency, multi-threading, apache airflow
Big data stream processing, Apache Flink, Apache Beam, database kernel, distributed query engines for analytics and data warehouses
CUDA, GPU processing, Tensor flow, Pandas, Python, Jupyter notebook, spark, Machine learning, building high performance scalable systems
Distributed systems, Apache Kafka, publish-subscribe, building and deploying large scale production systems, concurrency, multi-threading, C++, CPU processing, Java
Realtime stream processing, publish subscribe, columnar processing for data warehouses, concurrency, Java, multi-threading, C++,
```

Here are some examples of search queries on this data:

**Count the number of candidates that have "machine learning" and "gpu processing"**: This is a phrase search (more on this further in the document) where we are looking for exact match of phrases "machine learning" and "gpu processing", not necessarily in the same order in the original data.

```sql
SELECT SKILLS_COL 
FROM MyTable 
WHERE TEXT_MATCH(SKILLS_COL, '"Machine learning" AND "gpu processing"')
```

**Count the number of candidates that have "distributed systems" and either 'Java' or 'C++'**: This is a combination of searching for exact phrase "distributed systems" along with other terms.

```sql
SELECT SKILLS_COL 
FROM MyTable 
WHERE TEXT_MATCH(SKILLS_COL, '"distributed systems" AND (Java C++)')
```

### Query Log

Next, consider a snippet from a log file containing SQL queries handled by a database. Each line (query) in the file represents a column value in the `QUERY_LOG_COL` column in a Pinot table.

```sql
SELECT count(dimensionCol2) FROM FOO WHERE dimensionCol1 = 18616904 AND timestamp BETWEEN 1560988800000 AND 1568764800000 GROUP BY dimensionCol3 TOP 2500
SELECT count(dimensionCol2) FROM FOO WHERE dimensionCol1 = 18616904 AND timestamp BETWEEN 1560988800000 AND 1568764800000 GROUP BY dimensionCol3 TOP 2500
SELECT count(dimensionCol2) FROM FOO WHERE dimensionCol1 = 18616904 AND timestamp BETWEEN 1545436800000 AND 1553212800000 GROUP BY dimensionCol3 TOP 2500
SELECT count(dimensionCol2) FROM FOO WHERE dimensionCol1 = 18616904 AND timestamp BETWEEN 1537228800000 AND 1537660800000 GROUP BY dimensionCol3 TOP 2500
SELECT dimensionCol2, dimensionCol4, timestamp, dimensionCol5, dimensionCol6 FROM FOO WHERE dimensionCol1 = 18616904 AND timestamp BETWEEN 1561366800000 AND 1561370399999 AND dimensionCol3 = 2019062409 LIMIT 10000
SELECT dimensionCol2, dimensionCol4, timestamp, dimensionCol5, dimensionCol6 FROM FOO WHERE dimensionCol1 = 18616904 AND timestamp BETWEEN 1563807600000 AND 1563811199999 AND dimensionCol3 = 2019072215 LIMIT 10000
SELECT dimensionCol2, dimensionCol4, timestamp, dimensionCol5, dimensionCol6 FROM FOO WHERE dimensionCol1 = 18616904 AND timestamp BETWEEN 1563811200000 AND 1563814799999 AND dimensionCol3 = 2019072216 LIMIT 10000
SELECT dimensionCol2, dimensionCol4, timestamp, dimensionCol5, dimensionCol6 FROM FOO WHERE dimensionCol1 = 18616904 AND timestamp BETWEEN 1566327600000 AND 1566329400000 AND dimensionCol3 = 2019082019 LIMIT 10000
SELECT count(dimensionCol2) FROM FOO WHERE dimensionCol1 = 18616904 AND timestamp BETWEEN 1560834000000 AND 1560837599999 AND dimensionCol3 = 2019061805 LIMIT 0
SELECT count(dimensionCol2) FROM FOO WHERE dimensionCol1 = 18616904 AND timestamp BETWEEN 1560870000000 AND 1560871800000 AND dimensionCol3 = 2019061815 LIMIT 0
SELECT count(dimensionCol2) FROM FOO WHERE dimensionCol1 = 18616904 AND timestamp BETWEEN 1560871800001 AND 1560873599999 AND dimensionCol3 = 2019061815 LIMIT 0
SELECT count(dimensionCol2) FROM FOO WHERE dimensionCol1 = 18616904 AND timestamp BETWEEN 1560873600000 AND 1560877199999 AND dimensionCol3 = 2019061816 LIMIT 0
```

Here are some examples of search queries on this data:

**Count the number of queries that have GROUP BY**

```sql
SELECT COUNT(*) 
FROM MyTable 
WHERE TEXT_MATCH(QUERY_LOG_COL, '"group by"')
```

**Count the number of queries that have the SELECT count... pattern**

```sql
SELECT COUNT(*) 
FROM MyTable 
WHERE TEXT_MATCH(QUERY_LOG_COL, '"select count"')
```

**Count the number of queries that use BETWEEN filter on timestamp column along with GROUP BY**

```sql
SELECT COUNT(*) 
FROM MyTable 
WHERE TEXT_MATCH(QUERY_LOG_COL, '"timestamp between" AND "group by"')
```

Read on for concrete examples on each kind of query and step-by-step guides covering how to write text search queries in Pinot.

{% hint style="info" %}
A column in Pinot can be dictionary-encoded or stored RAW. In addition, we can create an inverted index and/or a sorted index on a dictionary-encoded column.

The text index is an addition to the type of **per-column indexes** users can create in Pinot. However, it only supports text index on a RAW column, not a dictionary-encoded column.
{% endhint %}

## Multi-column text index

{% hint style="info" %}
Multi-column text index was introduced in Pinot 1.4.0.
{% endhint %}

Since version 1.4.0, Pinot offers two types of text indexes:

* **Per-column (single-column) text index** -- stores a separate Lucene index and document ID mapping for each indexed column. This is the original text index type available before 1.4.0.
* **Per-segment (multi-column) text index** -- stores all indexed columns together in a single Lucene index with a single document ID mapping. This consolidates many small files into one index directory, reducing disk space, memory usage (including file handles), and index creation time. It is especially beneficial when the number of text-indexed columns is large (tens or hundreds).

At query time the multi-column text index behaves identically to the per-column index. You query it with the same `TEXT_MATCH` function and the same search expression syntax. The only difference is how the index is configured in the table config.

### When to use multi-column text index

The multi-column text index is a good fit when:

* You have many columns (tens or hundreds) that need text indexing. The consolidated Lucene directory dramatically reduces the number of open files per segment.
* You frequently query multiple text-indexed columns in the same query. Because the multi-column index shares a single document ID mapping, resolving doc IDs across columns is faster.
* You want to reduce overall disk and memory footprint for text indexes.

### Choosing between per-column and multi-column

| Property \ Type | Per-Column | Per-segment (multi-column) |
| --- | --- | --- |
| Querying speed | slower - especially when querying multiple columns | faster |
| Disk and memory usage | higher - each column uses separate set of Lucene files and document id mapping | lower - Lucene file size is smaller; only one document id mapping is used for all columns |
| Initial build time | higher - because each column uses separate Lucene files | lower - one set of Lucene files and one document id mapping is generated |
| Rebuild time | lower - rebuild affected columns only, other indexes are copied | higher - removes all files and rebuilds from scratch |

Benchmarks from [PR #16103](https://github.com/apache/pinot/pull/16103) show that with 50 indexed string columns, multi-column text index uses roughly 50% less disk space and builds approximately 30% faster than the equivalent per-column indexes.



## Enable a per-column text index

Enable a text index on a column in the [table configuration](../../reference/configuration-reference/table.md) by adding a new section with the name "fieldConfigList".

```json
"fieldConfigList":[
  {
     "name":"text_col_1",
     "encodingType":"RAW",
     "indexTypes":["TEXT"]
  },
  {
     "name":"text_col_2",
     "encodingType":"RAW",
     "indexTypes":["TEXT"]
  }
]
```

Each column that has a text index should also be specified as `noDictionaryColumns` in `tableIndexConfig`:

```json
"tableIndexConfig": {
   "noDictionaryColumns": [
     "text_col_1",
     "text_col_2"
 ]}
```

You can configure text indexes in the following scenarios:

* Adding a new table with text index enabled on one or more columns.
* Adding a new column with text index enabled to an existing table.
* Enabling a text index on an existing column.

{% hint style="info" %}
When you're using a text index, add the indexed column to the `noDictionaryColumns` columns list to reduce unnecessary storage overhead.

For instructions on that configuration property, see the [Raw value forward index](forward-index.md#raw-value-forward-index) documentation.
{% endhint %}

### Build a per-column text index on the dictionary

For a dictionary-encoded, single-value string column, set `fieldConfigList[].indexes.text.buildOnDictionary` to `true` to index each distinct value once in immutable segments. This can reduce Lucene index size for columns with repeated values. It defaults to `false`.

Consuming segments continue to use per-row indexing; the dictionary mode applies when Pinot builds an immutable segment. Queries still use `TEXT_MATCH(column, query)`. Rebuilding an existing index in a different mode requires an available source for the column values and row mapping; regenerate the segment from source if Pinot cannot rebuild it from its existing indexes.

## Enable a per-segment text index

Unlike the per-column text index (which is configured per column in `fieldConfigList`), the per-segment multi-column text index is configured once in `tableIndexConfig` by adding a `multiColumnTextIndexConfig` element.

### Full configuration example

```json
{
  "tableName": "myTable_OFFLINE",
  "tableType": "OFFLINE",
  "tableIndexConfig": {
    "noDictionaryColumns": ["hobbies", "skills", "titles"],
    "multiColumnTextIndexConfig": {
      "columns": ["hobbies", "skills", "titles"],
      "properties": {
        "caseSensitive": "false",
        "luceneUseCompoundFile": "false",
        "luceneMaxBufferSizeMB": "500"
      },
      "perColumnProperties": {
        "titles": {
          "caseSensitive": "true"
        },
        "skills": {
          "stopWordExclude": "it, those",
          "enablePrefixSuffixMatchingInPhraseQueries": "true"
        }
      }
    }
  }
}
```

The configuration has three parts:

| Field | Required | Description |
|---|---|---|
| `columns` | Yes | List of column names to include in the multi-column text index. |
| `properties` | No | Shared properties applied to all columns. |
| `perColumnProperties` | No | Per-column property overrides. Keys are column names; values are property maps. These override any matching key in `properties` for that specific column. |

{% hint style="info" %}
As with per-column text indexes, columns in a multi-column text index should also be listed in `noDictionaryColumns` to reduce unnecessary storage overhead.
{% endhint %}

### Shared properties (`properties`)

Shared properties apply to every column in the index. The following keys are allowed:

| Key | Description |
|---|---|
| `enableQueryCacheForTextIndex` | Enable Lucene query result caching. |
| `luceneUseCompoundFile` | Use Lucene compound file format to reduce open file handles. |
| `luceneMaxBufferSizeMB` | Maximum RAM buffer size (in MB) for the Lucene index writer. |
| `reuseMutableIndex` | Reuse the mutable index across real-time segments. |

In addition, all keys listed under per-column properties below are also valid as shared properties (they set the default for every column).

### Per-column properties (`perColumnProperties`)

Per-column properties override any shared property for a specific column. The following keys are allowed:

| Key | Description |
|---|---|
| `useANDForMultiTermTextIndexQueries` | Use AND as the default operator for multi-term queries (default is OR). |
| `enablePrefixSuffixMatchingInPhraseQueries` | Allow wildcard prefix/suffix matching inside phrase queries. |
| `stopWordInclude` | Comma-separated list of additional stop words to exclude during indexing and search. |
| `stopWordExclude` | Comma-separated list of default stop words to keep (un-exclude). |
| `caseSensitive` | Whether text matching is case-sensitive (`"true"` or `"false"`). |
| `luceneAnalyzerClass` | Fully qualified class name of a custom Lucene analyzer. |
| `luceneAnalyzerClassArgs` | Arguments for the custom analyzer constructor. |
| `luceneAnalyzerClassArgTypes` | Argument types for the custom analyzer constructor. |
| `luceneQueryParserClass` | Fully qualified class name of a custom Lucene query parser. |

{% hint style="info" %}
Keys that are only valid as shared properties (such as `luceneMaxBufferSizeMB`) are rejected at table-config validation time when placed in `perColumnProperties`.
{% endhint %}

### Validation rules

Pinot validates `multiColumnTextIndexConfig` when you create or update the table config:

* `columns` must contain at least one column.
* `columns` cannot contain duplicates.
* Keys under `properties` must be valid shared-property keys.
* Each key under `perColumnProperties` must match a column listed in `columns`.
* Each property under `perColumnProperties` must be one of the per-column keys listed above.

If any of these checks fail, Pinot rejects the table-config change instead of silently ignoring the invalid setting.

### Query syntax

You query multi-column text index columns using the same `TEXT_MATCH` function as single-column text indexes. Each `TEXT_MATCH` call targets a single column:

```sql
SELECT COUNT(*)
FROM myTable
WHERE TEXT_MATCH(hobbies, 'painting')
  AND TEXT_MATCH(skills, '"machine learning"')
```

All search expression types (phrase, term, boolean, prefix, regex) work identically to single-column text indexes.

### Limitations

* The multi-column text index does not support the `noRawDataForTextIndex` and `rawValueForTextIndex` properties. These properties control whether the raw forward index data is stored alongside the text index and are only applicable to per-column text indexes.
* When the multi-column text index needs to be rebuilt (for example, after a column is added or removed from the index), all columns are rebuilt from scratch. Per-column indexes can rebuild individual columns independently.
* Only one `multiColumnTextIndexConfig` can exist per table. All columns that should share a multi-column text index must be listed together.
* A column can appear in either the per-column text index configuration (`fieldConfigList` with `indexTypes: ["TEXT"]`) or in `multiColumnTextIndexConfig`, but not both.

## Text index creation

Once the text index is enabled on one or more columns through a [table configuration](../../reference/configuration-reference/table.md), segment generation code will automatically create the text index (per column).

Text index is supported for both offline and real-time segments.

On builds that include [Apache Pinot #20537](https://github.com/apache/pinot/pull/20537), rows in a consuming segment that are not yet searchable in its near-real-time Lucene index are unknown to `TEXT_MATCH` for that query. Neither `TEXT_MATCH` nor `NOT TEXT_MATCH` selects those rows on its own, even if column null handling is disabled.

On builds that include [Apache Pinot #20663](https://github.com/apache/pinot/pull/20663), boolean tests of a single `TEXT_MATCH` call in a filter follow the same rules. For example, `TEXT_MATCH(title, 'pinot') IS FALSE` and `NOT TEXT_MATCH(title, 'pinot')` select the same rows. Rows the index cannot yet search are excluded even by `IS NOT TRUE`, `IS NOT FALSE`, or `IN (TRUE, FALSE)`. This applies to filters such as `WHERE` and aggregate `FILTER` clauses, not to `TEXT_MATCH` results returned in the `SELECT` list.

When column null handling is enabled, a regular Lucene text index evaluates the stored default value for a null row. An index built with `buildOnDictionary` excludes null rows from both positive and negative text filters.

If Lucene rejects a document because an analyzed term exceeds 32,766 bytes, Pinot keeps the row but writes no text for that document in the affected index ([Apache Pinot #20628](https://github.com/apache/pinot/pull/20628)). The limit applies to each analyzed term, not to the whole input string. The same behavior applies when the configured analyzer rejects the document's value ([Apache Pinot #20661](https://github.com/apache/pinot/pull/20661)). This covers both per-column and multi-column Lucene indexes: searches for specific terms cannot match that document, but a match-all query (`*:*`) still includes the row.

During an immutable segment build or rebuild, including real-time segment commit and index creation on reload, Pinot logs a warning and continues regardless of `continueOnError`. Transient analyzer failures, such as I/O errors and timeouts, still fail the build, as do other indexing errors that aren't document rejections. If a custom analyzer rejects every value, the affected index can build successfully without any searchable text. Check build logs for warnings and verify that the analyzer accepts the input values.

### Text parsing and tokenization

The original text document (denoted by a value in the column that has text index enabled) is parsed, tokenized and individual "indexable" terms are extracted. These terms are inserted into the index.

Pinot's text index is built on top of Lucene. Lucene's **standard english text tokenizer** generally works well for most classes of text. To build a custom text parser and tokenizer to suit particular user requirements, this can be made configurable for the user to specify on a per-column text-index basis.

There is a default set of "stop words" built in Pinot's text index. This is a set of high frequency words in English that are excluded for search efficiency and index size, including:

```csv
"a", "an", "and", "are", "as", "at", "be", "but", "by", "for", "if", "in", "into", "is", "it",
"no", "not", "of", "on", "or", "such", "that", "the", "their", "then", "than", "there", "these", 
"they", "this", "to", "was", "will", "with", "those"
```

Any occurrence of these words will be ignored by the tokenizer during index creation and search.

In some cases, users might want to customize the set. A good example would be when `IT` (Information Technology) appears in the text that collides with "it", or some context-specific words that are not informative in the search. To do this, one can config the words in `fieldConfig` to include/exclude from the default stop words:

```json
"fieldConfigList":[
  {
     "name":"text_col_1",
     "encodingType":"RAW",
     "indexType":"TEXT",
     "properties": {
        "stopWordInclude": "incl1, incl2, incl3",
        "stopWordExclude": "it"
     }
  }
]
```

The words should be **comma separated** and in **lowercase**. Words appearing in both lists will be excluded as expected.

## Writing text search queries

The `TEXT_MATCH` function enables using text search in SQL.

```sql
TEXT_MATCH(text_column_name, search_expression [, options])
```

- `text_column_name` must be a single-valued column with a text index.
- `search_expression` must be a single-valued string literal containing the Lucene query.
- `options` is an optional parser-options string described in [TEXT_MATCH Query Options](#text_match-query-options).

`TEXT_MATCH` returns a BOOLEAN value. You can use it as a filter predicate in `WHERE`, and you can also project or sort on it like any other boolean expression:

```sql
SELECT COUNT(*) FROM Foo WHERE TEXT_MATCH(text_col, 'pinot')

SELECT id, TEXT_MATCH(text_col, 'pinot') AS matched
FROM Foo
ORDER BY TEXT_MATCH(text_col, 'pinot') DESC, id

SELECT TEXT_MATCH(text_col, 'pinot') AS matched, COUNT(*)
FROM Foo
GROUP BY 1
```

Common placements include:

- `WHERE`
- `SELECT`
- `CASE WHEN`
- `ORDER BY`
- `GROUP BY`

When you use `TEXT_MATCH` in `WHERE`, you can combine it with other filter operators. For example:

```sql
SELECT COUNT(*) FROM Foo WHERE TEXT_MATCH(...) AND some_other_column_1 > 20000
SELECT COUNT(*) FROM Foo WHERE TEXT_MATCH(...) AND some_other_column_1 > 20000 AND some_other_column_2 < 100000
```

You can combine multiple `TEXT_MATCH` filter clauses:

```sql
SELECT COUNT(*) FROM Foo WHERE TEXT_MATCH(text_col_1, ....) AND TEXT_MATCH(text_col_2, ...)
```

In practice, Pinot supports `TEXT_MATCH` across selection, aggregation, and aggregation-with-group-by queries. When it appears outside `WHERE`, Pinot evaluates the expression for each row and returns the boolean result.

The search expression (the second argument to `TEXT_MATCH` function) is the query string that Pinot will use to perform text search on the column's text index.

## Rank results by text relevance

Use `TEXT_SCORE` to rank matching rows by Lucene relevance (BM25 by default). It returns zero for nonmatching rows; use `TEXT_MATCH` to filter, because a matching row can also score zero.

```sql
TEXT_SCORE(column, 'query' [, 'options' [, 'stats']])
TEXT_SCORE_STATS(column, 'query' [, 'options'])
```

```sql
SELECT id, TEXT_SCORE(title, 'wireless headphones') AS score
FROM products
WHERE TEXT_MATCH(title, 'wireless headphones')
ORDER BY score DESC
LIMIT 10;
```

Both functions require a single-valued `STRING` column with a Lucene index built per row. They support consuming and immutable segments, including multi-column indexes. They do not support dictionary-built indexes or queries with row-level security filters. The optional `options` string uses the [same parser options as TEXT_MATCH](#text_match-query-options).

### Use the same scoring statistics across segments

By default, each segment scores using its own term statistics, so scores are only approximately comparable across segments. To use the same statistics everywhere, first run:

```sql
SELECT TEXT_SCORE_STATS(title, 'wireless headphones') AS stats
FROM products;
```

Pass the returned JSON string as the fourth argument to `TEXT_SCORE`, using the same search expression and parser options in both queries. Use `''` for the third argument when using the default parser. If the index changes and the saved statistics become inconsistent, collect them again.

The statistics include all indexed documents in the segments that survive pruning, not just rows that pass row filters. They can include superseded upsert rows and rows from segments that overlap the hybrid time boundary. The statistics query does not support `GROUP BY`, aggregate `FILTER` clauses, or combining `TEXT_SCORE_STATS` with other aggregate types. Use local scoring for queries whose scoring terms can expand differently by segment, such as fuzzy queries.

## TEXT\_MATCH Query Options

The `TEXT_MATCH` function supports an optional third parameter for specifying Lucene query parser options at query time. This allows for flexible and advanced text search without changing table configuration.

**Function Signature:**
```sql
TEXT_MATCH(text_column_name, search_expression [, options])
```
- `text_column_name`: Name of the column to perform text search on.
- `search_expression`: The query string for text search.
- `options` (optional): Comma-separated string of key-value pairs to control query parsing and search behavior.

**Available Options:**

| Option                  | Values                                           | Description                                                                                 |
|-------------------------|--------------------------------------------------|---------------------------------------------------------------------------------------------|
| `parser`                | `CLASSIC`, `STANDARD`, `COMPLEX`, `MATCHPHRASE`  | Selects the Lucene query parser to use. Default is `CLASSIC`. `MATCHPHRASE` uses the phrase-oriented parser that also supports prefix matching on the last term. |
| `allowLeadingWildcard`  | `true`, `false`                                  | Allows queries to start with a wildcard (e.g., `*term`). Default is `false`.                |
| `defaultOperator`       | `AND`, `OR`                                      | Sets the default boolean operator for multi-term queries. Default is `OR`.                  |
| `enablePrefixMatch`     | `true`, `false`                                  | Only applies with `parser=MATCHPHRASE`. When `true`, Pinot treats the last term as a prefix match instead of an exact match. Default is `false`. |
| `slop`                  | Non-negative integer                             | Only applies with `parser=MATCHPHRASE`. Controls how many positions apart phrase terms may appear. Default is `0`. |
| `inOrder`               | `true`, `false`                                  | Only applies with `parser=MATCHPHRASE`. Controls whether phrase terms must appear in query order. Default is `true`. |

**Examples:**
```sql
-- Use CLASSIC parser with leading wildcard support
SELECT * FROM myTable WHERE TEXT_MATCH(myCol, '*search*', 'parser=CLASSIC, allowLeadingWildcard=true')

-- Use STANDARD parser with AND operator
SELECT * FROM myTable WHERE TEXT_MATCH(myCol, 'term1 term2', 'parser=STANDARD, defaultOperator=AND')

-- Use COMPLEX parser for advanced queries
SELECT * FROM myTable WHERE TEXT_MATCH(myCol, 'complex query', 'parser=COMPLEX')

-- Use MATCHPHRASE for exact phrase matching
SELECT * FROM myTable WHERE TEXT_MATCH(myCol, 'realtime streaming system', 'parser=MATCHPHRASE')

-- Let the last term act as a prefix and allow one-position gaps
SELECT * FROM myTable
WHERE TEXT_MATCH(myCol, 'Tensor database', 'parser=MATCHPHRASE,enablePrefixMatch=true,slop=1')
```

### Phrase query

This query is used to seek out an exact match of a given phrase, where terms in the user-specified phrase appear in the same order in the original text document.

The following example reuses the earlier example of resume text data containing 14 documents to walk through queries. In this sentence, "document" means the column value. The data is stored in the `SKILLS_COL` column and we have created a text index on this column.

```csv
Java, C++, worked on open source projects, coursera machine learning
Machine learning, Tensor flow, Java, Stanford university,
Distributed systems, Java, C++, Go, distributed query engines for analytics and data warehouses, Machine learning, spark, Kubernetes, transaction processing
Java, Python, C++, Machine learning, building and deploying large scale production systems, concurrency, multi-threading, CPU processing
C++, Python, Tensor flow, database kernel, storage, indexing and transaction processing, building large scale systems, Machine learning
Amazon EC2, AWS, hadoop, big data, spark, building high performance scalable systems, building and deploying large scale production systems, concurrency, multi-threading, Java, C++, CPU processing
Distributed systems, database development, columnar query engine, database kernel, storage, indexing and transaction processing, building large scale systems
Distributed systems, Java, realtime streaming systems, Machine learning, spark, Kubernetes, distributed storage, concurrency, multi-threading
CUDA, GPU, Python, Machine learning, database kernel, storage, indexing and transaction processing, building large scale systems
Distributed systems, Java, database engine, cluster management, docker image building and distribution
Kubernetes, cluster management, operating systems, concurrency, multi-threading, apache airflow, Apache Spark,
Apache spark, Java, C++, query processing, transaction processing, distributed storage, concurrency, multi-threading, apache airflow
Big data stream processing, Apache Flink, Apache Beam, database kernel, distributed query engines for analytics and data warehouses
CUDA, GPU processing, Tensor flow, Pandas, Python, Jupyter notebook, spark, Machine learning, building high performance scalable systems
Distributed systems, Apache Kafka, publish-subscribe, building and deploying large scale production systems, concurrency, multi-threading, C++, CPU processing, Java
Realtime stream processing, publish subscribe, columnar processing for data warehouses, concurrency, Java, multi-threading, C++,
C++, Java, Python, realtime streaming systems, Machine learning, spark, Kubernetes, transaction processing, distributed storage, concurrency, multi-threading, apache airflow
Databases, columnar query processing, Apache Arrow, distributed systems, Machine learning, cluster management, docker image building and distribution
Database engine, OLAP systems, OLTP transaction processing at large scale, concurrency, multi-threading, GO, building large scale systems
```

This example queries the `SKILLS_COL` column to look for documents where each matching document MUST contain phrase "Distributed systems":

```sql
SELECT SKILLS_COL 
FROM MyTable 
WHERE TEXT_MATCH(SKILLS_COL, '"Distributed systems"')
```

The search expression is '\\"Distributed systems\\"'

* The search expression is **always specified within single quotes** '\<your expression>'
* Since we are doing a phrase search, the **phrase should be specified within double quotes** inside the single quotes and the **double quotes should be escaped**
  * '\\"\<your phrase>\\"'

The above query will match the following documents:

```csv
Distributed systems, Java, C++, Go, distributed query engines for analytics and data warehouses, Machine learning, spark, Kubernetes, transaction processing
Distributed systems, database development, columnar query engine, database kernel, storage, indexing and transaction processing, building large scale systems
Distributed systems, Java, realtime streaming systems, Machine learning, spark, Kubernetes, distributed storage, concurrency, multi-threading
Distributed systems, Java, database engine, cluster management, docker image building and distribution
Distributed systems, Apache Kafka, publish-subscribe, building and deploying large scale production systems, concurrency, multi-threading, C++, CPU processing, Java
Databases, columnar query processing, Apache Arrow, distributed systems, Machine learning, cluster management, docker image building and distribution
```

But it won't match the following document:

```csv
Distributed data processing, systems design experience
```

This is because the phrase query looks for the phrase occurring in the original document **"as is"**. The terms as specified by the user in phrase should be in the **exact same order in the original document** for the document to be considered as a match.

**NOTE:** Matching is always done in a case-insensitive manner.

The next example queries the `SKILLS_COL` column to look for documents where each matching document MUST contain phrase "query processing":

```sql
SELECT SKILLS_COL 
FROM MyTable 
WHERE TEXT_MATCH(SKILLS_COL, '"query processing"')
```

The above query will match the following documents:

```csv
Apache spark, Java, C++, query processing, transaction processing, distributed storage, concurrency, multi-threading, apache airflow
Databases, columnar query processing, Apache Arrow, distributed systems, Machine learning, cluster management, docker image building and distribution"
```

### Term query

Term queries are used to search for individual terms.

This example will query the `SKILLS_COL` column to look for documents where each matching document MUST contain the term 'Java'.

As mentioned earlier, the search expression is always within single quotes. However, since this is a term query, we don't have to use double quotes within single quotes.

```sql
SELECT SKILLS_COL 
FROM MyTable 
WHERE TEXT_MATCH(SKILLS_COL, 'Java')
```

### Composite query using Boolean operators

The Boolean operators `AND` and `OR` are supported and we can use them to build a composite query. Boolean operators can be used to combine phrase and term queries in any arbitrary manner

This example queries the `SKILLS_COL` column to look for documents where each matching document MUST contain the phrases "machine learning" and "tensor flow". This combines two phrases using the `AND` Boolean operator.

```sql
SELECT SKILLS_COL 
FROM MyTable 
WHERE TEXT_MATCH(SKILLS_COL, '"Machine learning" AND "Tensor Flow"')
```

The above query will match the following documents:

```csv
Machine learning, Tensor flow, Java, Stanford university,
C++, Python, Tensor flow, database kernel, storage, indexing and transaction processing, building large scale systems, Machine learning
CUDA, GPU processing, Tensor flow, Pandas, Python, Jupyter notebook, spark, Machine learning, building high performance scalable systems
```

This example queries the `SKILLS_COL` column to look for documents where each document MUST contain the phrase "machine learning" and the terms 'gpu' and 'python'. This combines a phrase and two terms using Boolean operators.

```sql
SELECT SKILLS_COL 
FROM MyTable 
WHERE TEXT_MATCH(SKILLS_COL, '"Machine learning" AND gpu AND python')
```

The above query will match the following documents:

```csv
CUDA, GPU, Python, Machine learning, database kernel, storage, indexing and transaction processing, building large scale systems
CUDA, GPU processing, Tensor flow, Pandas, Python, Jupyter notebook, spark, Machine learning, building high performance scalable systems
```

When using Boolean operators to combine term(s) and phrase(s) or both, note that:

* The matching document can contain the terms and phrases in any order.
* The matching document may not have the terms adjacent to each other (if this is needed, use appropriate phrase query).

Use of the OR operator is implicit. In other words, if phrase(s) and term(s) are not combined using AND operator in the search expression, the OR operator is used by default:

This example queries the `SKILLS_COL` column to look for documents where each document MUST contain ANY one of:

* phrase "distributed systems" OR
* term 'java' OR
* term 'C++'.

```sql
SELECT SKILLS_COL 
FROM MyTable 
WHERE TEXT_MATCH(SKILLS_COL, '"distributed systems" Java C++')
```

Grouping using parentheses is supported:

This example queries the `SKILLS_COL` column to look for documents where each document MUST contain

* phrase "distributed systems" AND
* at least one of the terms Java or C++

Here the terms Java and C++ are grouped without any operator, which implies the use of OR. The root operator AND is used to combine this with phrase "distributed systems"

```sql
SELECT SKILLS_COL 
FROM MyTable 
WHERE TEXT_MATCH(SKILLS_COL, '"distributed systems" AND (Java C++)')
```

### Prefix query

Prefix queries can be done in the context of a single term. We can't use prefix matches for phrases.

This example queries the `SKILLS_COL` column to look for documents where each document MUST contain text like stream, streaming, streams etc

```sql
SELECT SKILLS_COL 
FROM MyTable 
WHERE TEXT_MATCH(SKILLS_COL, 'stream*')
```

The above query will match the following documents:

```csv
Distributed systems, Java, realtime streaming systems, Machine learning, spark, Kubernetes, distributed storage, concurrency, multi-threading
Big data stream processing, Apache Flink, Apache Beam, database kernel, distributed query engines for analytics and data warehouses
Realtime stream processing, publish subscribe, columnar processing for data warehouses, concurrency, Java, multi-threading, C++,
C++, Java, Python, realtime streaming systems, Machine learning, spark, Kubernetes, transaction processing, distributed storage, concurrency, multi-threading, apache airflow
```

### Regular Expression Query

Phrase and term queries work on the fundamental logic of looking up the terms in the text index. The original text document (a value in the column with text index enabled) is parsed, tokenized, and individual "indexable" terms are extracted. These terms are inserted into the index.

Based on the nature of the original text and how the text is segmented into tokens, it is possible that some terms don't get indexed individually. In such cases, it is better to use regular expression queries on the text index.

Consider a server log as an example where we want to look for exceptions. A regex query is suitable here as it is unlikely that 'exception' is present as an individual indexed token.

Syntax of a regex query is slightly different from queries mentioned earlier. The regular expression is written between a pair of forward slashes (/).

```sql
SELECT SKILLS_COL 
FROM MyTable 
WHERE text_match(SKILLS_COL, '/.*Exception/')
```

The above query will match any text document containing "exception".

### Phrase search with wildcard term matching

Phrase search with wildcard and prefix term matching can match patterns like "_pache pino_" to the text "Apache Pinot" directly. The kind of queries is very common in use case like log search where user needs to search substrings across term boundary in long text. To enable such search (which can be more costly because Lucene by default does not allow \* to start a pattern to avoid costly term matching), one can add a new config key to the column text index config:

```json
"fieldConfigList":[
  {
     "name":"text_col_1",
     "encodingType":"RAW",
     "indexType":"TEXT",
     "properties": {
        "enablePrefixSuffixMatchingInPhraseQueries": "true"
     }
  }
]
```

With this config enabled, one can now perform the pharse wildcard search using the following syntax like

```sql
SELECT SKILLS_COL 
FROM MyTable 
WHERE text_match(SKILLS_COL, '*pache pino*')
```

to match the string "Apache pinot" in the SIKLLS\_COL. Boolean expressions like '_pache pino_ AND _apche luce_' are are supported.

### Deciding Query Types

Combining phrase and term queries using Boolean operators and grouping lets you build a complex text search query expression.

The key thing to remember is that phrases should be used when the order of terms in the document is important and when separating the phrase into individual terms doesn't make sense from end user's perspective.

An example would be phrase "machine learning".

```sql
TEXT_MATCH(column, '"machine learning"')
```

However, if we are searching for documents matching Java and C++ terms, using phrase query "Java C++" will actually result in in partial results (could be empty too) since now we are relying the on the user specifying these skills in the exact same order (adjacent to each other) in the resume text.

```sql
TEXT_MATCH(column, '"Java C++"')
```

Term query using Boolean AND operator is more appropriate for such cases

```sql
TEXT_MATCH(column, 'Java AND C++')
```

### Text Index Tuning

To improve Lucene index creation time, some configs have been provided. Field Config properties `luceneUseCompoundFile` and `luceneMaxBufferSizeMB` can provide faster index writing at but may increase file descriptors and/or memory pressure.

#### Cluster Configuration for Text Search
When text search queries contain too many terms or clauses, Lucene may throw `TooManyClauses` exceptions, causing query failures. This commonly occurs with:
- Complex boolean queries with many OR conditions
- Wildcard queries that expand to many terms
- Queries with large numbers of search terms
To handle such cases, you can increase the maximum clause count at the cluster level. See the [cluster configuration reference](../../reference/configuration-reference/cluster.md) for the `pinot.lucene.max.clause.count` setting.

## Configuration parameters

The text index supports the following configuration parameters in the `indexes.text` object of `fieldConfigList`:

| Parameter | Default | Description |
| --- | --- | --- |
| `fst` | - | FST type to use: `LUCENE` or `NATIVE` |
| `rawValue` | - | Whether to store raw text values |
| `queryCache` | false | Enable Lucene query result cache |
| `useANDForMultiTermQueries` | false | Use AND (instead of OR) for multi-term queries |
| `stopWordsInclude` | [] | Additional stop words to include |
| `stopWordsExclude` | [] | Default stop words to exclude |
| `luceneUseCompoundFile` | true | Use Lucene compound file format |
| `luceneMaxBufferSizeMB` | 500 | Maximum RAM buffer size for the Lucene index writer |
| `luceneAnalyzerClass` | StandardAnalyzer | Custom Lucene analyzer class name |
| `luceneAnalyzerClassArgs` | - | Arguments for the custom analyzer constructor |
| `luceneAnalyzerClassArgTypes` | - | Argument types for the custom analyzer constructor |
| `luceneQueryParserClass` | QueryParser | Custom Lucene query parser class name |
| `enablePrefixSuffixMatchingInPhraseQueries` | false | Enable prefix/suffix matching in phrase queries |
| `reuseMutableIndex` | false | Reuse the mutable index across real-time segments |
| `luceneNRTCachingDirectoryMaxBufferSizeMB` | 0 | Max buffer size for NRT caching directory (0 = disabled) |
| `useLogByteSizeMergePolicy` | false | Use log-byte-size merge policy for Lucene segments |
| `docIdTranslatorMode` | Default | Doc ID translator mode: `Default`, `TryOptimize`, or `Skip` |
| `caseSensitive` | false | Whether the text index should be case-sensitive |
| `storeInSegmentFile` | false | Store the text index inside the segment file |

### Custom analyzer constructor arguments

Set `luceneAnalyzerClass` to a class that extends Lucene's `Analyzer`. On Pinot releases with extension type validation, `luceneAnalyzerClassArgTypes` accepts `java.lang.String`, the boxed primitive types (`java.lang.Boolean`, `Byte`, `Short`, `Integer`, `Long`, `Float`, `Double`, and `Character`, each fully qualified), and their `.TYPE` forms for primitive parameters. For example, use `java.lang.Integer.TYPE` for an `int` parameter or `java.lang.Integer` for an `Integer` parameter. Match the analyzer's public constructor exactly. Before upgrading, replace any unsupported argument types with a constructor that takes supported types.

### Split log text on non-alphanumeric characters

Choose Pinot's `AlphanumericAnalyzer` when you want punctuation to split terms without losing digits. It keeps consecutive Unicode letters and digits together and lowercases them by default. For example, `send_Email status=200 HTTP2` produces `send`, `email`, `status`, `200`, and `http2`.

In the column's `indexes.text` configuration, set:

```json
{
  "luceneAnalyzerClass": "org.apache.pinot.segment.local.segment.index.text.AlphanumericAnalyzer"
}
```

To preserve case, also set `luceneAnalyzerClassArgs` to `"true"` and `luceneAnalyzerClassArgTypes` to `"java.lang.Boolean.TYPE"`. Pinot uses the configured analyzer for both indexing and query analysis. Changing the table configuration alone does not update existing single-column text indexes on reload. Rebuild those indexes or regenerate their segments to apply the new tokenization across the table.

### Example with custom parameters

```json
{
  "fieldConfigList": [
    {
      "name": "logLine",
      "encodingType": "RAW",
      "indexes": {
        "text": {
          "luceneAnalyzerClass": "org.apache.lucene.analysis.standard.StandardAnalyzer",
          "luceneMaxBufferSizeMB": 200,
          "useANDForMultiTermQueries": true,
          "stopWordsInclude": ["the", "a", "an"],
          "caseSensitive": false,
          "queryCache": true
        }
      }
    }
  ]
}
```
