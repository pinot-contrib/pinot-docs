# User-Defined Functions (UDFs)

Pinot currently supports two ways for you to implement your own functions:

* Groovy Scripts
* Scalar Functions

### Groovy Scripts

Groovy query functions are not supported when brokers send queries to servers over gRPC, even if Groovy is enabled at the broker or table. Use a built-in or registered scalar function for queries that need to run on that transport.

Pinot allows you to run any function using [Apache Groovy](https://groovy-lang.org) scripts. The syntax for executing Groovy script within the query is as follows:

**`GROOVY('result value metadata json', ''groovy script', arg0, arg1, arg2...)`**

This function will execute the groovy script using the arguments provided and return the result that matches the provided result value metadata. \*\*\*\* The function requires the following arguments:

* `Result value metadata json` - json string representing result value metadata. Must contain non-null keys `resultType` and `isSingleValue`.
* `Groovy script to execute`- groovy script string, which uses `arg0`, `arg1`, `arg2` etc to refer to the arguments provided within the script
* `arguments` - pinot columns/other transform functions that are arguments to the groovy script

**Examples**

* Add colA and colB and return a single-value INT\
  `groovy( '{"returnType":"INT","isSingleValue":true}', 'arg0 + arg1', colA, colB)`\\
*   Find the max element in mvColumn array and return a single-value INT

    `groovy('{"returnType":"INT","isSingleValue":true}', 'arg0.toList().max()', mvColumn)`\\
*   Find all elements of the array mvColumn and return as a multi-value LONG column

    `groovy('{"returnType":"LONG","isSingleValue":false}', 'arg0.findIndexValues{ it > 5 }', mvColumn)`\\
*   Multiply length of array mvColumn with colB and return a single-value DOUBLE

    `groovy('{"returnType":"DOUBLE","isSingleValue":true}', 'arg0 * arg1', arraylength(mvColumn), colB)`\\
*   Find all indexes in mvColumnA which have value `foo`, add values at those indexes in mvColumnB

    `groovy( '{"returnType":"DOUBLE","isSingleValue":true}', 'def x = 0; arg0.eachWithIndex{item, idx-> if (item == "foo") {x = x + arg1[idx] }}; return x' , mvColumnA, mvColumnB)`\\
*   Switch case which returns a FLOAT value depending on length of mvCol array

    `groovy('{\"returnType\":\"FLOAT\", \"isSingleValue\":true}', 'def result; switch(arg0.length()) { case 10: result = 1.1; break; case 20: result = 1.2; break; default: result = 1.3;}; return result.floatValue()', mvCol)` \\
*   Any Groovy script which takes no arguments

    `groovy('new Date().format( "yyyyMMdd" )', '{"returnType":"STRING","isSingleValue":true}')`

:warning: Note that Groovy script doesn't accept Built-In ScalarFunction that's specific to Pinot queries. See the section below for more information.

:warning: **Enabling Groovy**

Allowing execuatable Groovy in queries can be a security vulnerability. Use caution and be aware of the security risks if you decide to allow groovy. If you would like to enable Groovy in Pinot queries, you can set the following broker config.

`pinot.broker.disable.query.groovy=false`

If not set, Groovy in queries is disabled by default.

The above configuration applies across the entire Pinot cluster. If you want a table level override to enable/disable Groovy queries, the following property can be set in the query table config.

```json
{
  "tableName": "myTable",
  "tableType": "OFFLINE",
 
  "query" : {
    "disableGroovy": false
  }
}
```

In the single-stage query engine, the broker applies the enclosing query's Groovy policy to nested expressions it validates, including nested data-source queries and `IN_PARTITIONED_SUBQUERY`. If that policy disables Groovy, the broker rejects the query with a query validation error. The existing broker and table settings still apply.

The broker also checks expressions added by a table's `expressionOverrideMap`. With query Groovy disabled, an override that adds Groovy can cause a query validation error, including for `EXPLAIN`. If a query only hits this restriction when split between a base table and a materialized view, Pinot runs it on the base table alone. To keep these queries working without Groovy, use built-in functions or derived columns in the overrides. See [Apache Pinot #20725](https://github.com/apache/pinot/pull/20725).

### Scalar Functions

Since the 0.5.0 release, Pinot supports custom functions that return a single output for multiple inputs. Examples of scalar functions can be found in [StringFunctions](../transformations.md#core-families) and [DateTimeFunctions](../transformations.md#core-families)

Pinot automatically identifies and registers all the functions that have the `@ScalarFunction` annotation.

Only Java methods are supported.

#### Adding user defined scalar functions

You can add new scalar functions as follows:

* Create a new java project. Make sure the package name begins with `org.apache.pinot` and has `.function.` somewhere in it
* In your java project include the dependency

{% tabs %}
{% tab title="Maven" %}
```
<dependency>
  <groupId>org.apache.pinot</groupId>
  <artifactId>pinot-common</artifactId>
  <version>1.2.0</version>
 </dependency>
```
{% endtab %}

{% tab title="Gradle" %}
```
include 'org.apache.pinot:pinot-common:1.2.0'
```
{% endtab %}
{% endtabs %}

* Annotate your methods with `@ScalarFunction` annotation. Make sure the method is `static` and returns only a single value output. The input and output can have one of the following types -
  * Integer
  * Long
  * Double
  * String

```
//Example Scalar function

@ScalarFunction
static String mySubStr(String input, Integer beginIndex) {
  return input.substring(beginIndex);
}
```

#### Declare function volatility for ingestion

If a scalar UDF can be used in a persisted ingestion transform, declare its volatility accurately. Pinot accepts only `IMMUTABLE` scalar functions in new or changed ingestion transforms. `IMMUTABLE` functions depend only on their explicit arguments; `STABLE` functions can change between queries; and `VOLATILE` functions can change for each invocation or have side effects. `STABLE` and `VOLATILE` functions remain available in queries but are not valid in new or changed persisted ingestion transforms.

`@ScalarFunction` defaults to `IMMUTABLE` for compatibility. Leave that default only when it is correct for the function. For a UDF that reads time, randomness, mutable state, or an external system, set the appropriate category explicitly:

```java
import org.apache.pinot.spi.annotations.FunctionVolatility;
import org.apache.pinot.spi.annotations.ScalarFunction;

@ScalarFunction(volatility = FunctionVolatility.VOLATILE)
static long currentTime() {
  return System.currentTimeMillis();
}
```

Function volatility is separate from `isDeterministic`, which controls Pinot's compile-time query evaluation behavior. A UDF with `isDeterministic = false` is also treated as `VOLATILE` for persisted ingestion-transform validation.

* Place the compiled JAR in the `/plugins` directory in pinot. You will need to restart all Pinot instances if they are already running.
* Now, you can use the function in a query as follows:

```
SELECT mysubstr(playerName, 4) 
FROM baseballStats
```

:warning: Note that the function name in SQL is the same as the function name in Java. The SQL function name is case-insensitive as well.
