---
description: >-
  Apache Pinot's multi-stage engine supports distributed SQL joins, including
  FULL OUTER JOIN. See examples of inner, outer, cross, semi, anti, and ASOF joins.
---

# JOINs

Use the [multi-stage engine (MSE)](sse-vs-mse.md#how-to-enable-mse) to join two fact tables, such as orders and payments, or a fact table and a dimension table, such as orders and customers. For a list of supported joins, see the [SQL reference](sql-reference.md#joins-mse-only).

For an equality join, Pinot can [partition both inputs by the join keys](multi-stage-query/join-strategies/query-time-partition-join-strategy.md) at query time. You can run the join without colocating the tables or building a star-tree index.

See [Optimizing joins](multi-stage-query/optimizing-joins.md) for ways to reduce data movement and memory use, and [Query-time joins in Apache Pinot 1.0](https://startree.ai/resources/query-time-joins-in-apache-pinot-1-0/) for background.

## INNER JOIN

The inner join selects rows that have matching values in both tables.

### **Syntax**

{% code overflow="wrap" %}
```sql
SELECT myTable.column1,myTable.column2,myOtherTable.column1,....
FROM mytable INNER JOIN table2
ON table1.matching_column = myOtherTable.matching_column;
```
{% endcode %}

### Example of inner join

Joins a table containing user transactions with a table containing promotions shown to the users, to show the spending for every userID.

{% code overflow="wrap" %}
```sql
SELECT 
  p.userID, t.spending_val

FROM promotion AS p JOIN transaction AS t 
  ON p.userID = t.userID

WHERE
  p.promotion_val > 10
  AND t.transaction_type IN ('CASH', 'CREDIT')  
  AND t.transaction_epoch >= p.promotion_start_epoch
  AND t.transaction_epoch < p.promotion_end_epoch  
```
{% endcode %}

## LEFT JOIN

A left join returns all values from the left relation and the matched values from the right table, or appends NULL if there is no match. Also referred to as a left outer join.

### **Syntax:**

{% code overflow="wrap" %}
```sql
SELECT myTable.column1,table1.column2,myOtherTable.column1,....
FROM myTable LEFT JOIN myOtherTable
ON myTable.matching_column = myOtherTable.matching_column;
```
{% endcode %}

## RIGHT JOIN

A right join returns all values from the right relation and the matched values from the left relation, or appends NULL if there is no match. It is also referred to as a right outer join.

### Syntax:

{% code overflow="wrap" %}
```sql
SELECT table1.column1,table1.column2,table2.column1,....
FROM table1 
RIGHT JOIN table2
ON table1.matching_column = table2.matching_column;
```
{% endcode %}

## FULL JOIN

`FULL JOIN` and `FULL OUTER JOIN` are equivalent. Pinot returns every matching pair and keeps unmatched rows from both inputs, filling in `NULL` for the missing side. Pinot added full joins in [0.12.0](../../reference/releases/0.12.0.md#new-join-semantics-support).

For example, reconcile orders and payments by order ID. Order 1 has no payment, order 2 has a matching payment, and the payment for order 3 has no matching order.

{% code overflow="wrap" %}
```sql
SET useMultistageEngine = true;

SELECT o.order_id, p.order_id AS payment_order_id
FROM (VALUES (1), (2)) AS o(order_id)
FULL OUTER JOIN (VALUES (2), (3)) AS p(order_id)
  ON o.order_id = p.order_id
ORDER BY COALESCE(o.order_id, p.order_id);
```
{% endcode %}

| order_id | payment_order_id |
| --- | --- |
| 1 | `NULL` |
| 2 | 2 |
| `NULL` | 3 |

## CROSS JOIN

A cross join returns the Cartesian product of two relations. If no WHERE clause is used along with CROSS JOIN, this produces a result set that is the number of rows in the first table multiplied by the number of rows in the second table. If a WHERE clause is included with CROSS JOIN, it functions like an [INNER JOIN](joins.md#inner-join).

### **Syntax:**

```sql
SELECT * 
FROM table1 
CROSS JOIN table2;
```

## SEMI JOIN

Semi-join returns rows from the first table where matches are found in the second table. Returns one copy of each row in the first table for which a match is found.

### **Syntax:**

```sql
SELECT myTable.column1, myOtherTable.column1
 FROM myOtherTable
 WHERE EXISTS [ join_criteria ]
```

Some subqueries, like the following are also implemented as a semi-join under the hood:

```sql
SELECT table1.strCol
 FROM  table1
 WHERE table1.intCol IN (select table2.anotherIntCol from table2 where ...)
```

## ANTI JOIN

Anti-join returns rows from the first table where no matches are found in the second table. Returns one copy of each row in the first table for which no match is found.

### **Syntax:**

```sql
SELECT myTable.column1, myOtherTable.column1
 FROM myOtherTable
 WHERE NOT EXISTS [ join_criteria ]
```

Some subqueries, like the following are also implemented as an anti-join under the hood:

```sql
SELECT table1.strCol
 FROM  table1
 WHERE table1.intCol NOT IN (select table2.anotherIntCol from table2 where ...)
```

## Equi join

An equi join uses an equality operator to match a single or multiple column values of the relative tables.&#x20;

### **Syntax:**

```sql
SELECT *
FROM table1 
JOIN table2
[ON (join_condition)]

OR

SELECT column_list 
FROM table1, table2....
WHERE table1.column_name =
table2.column_name; 
```

## ASOF JOIN

An `ASOF JOIN` selects rows from two tables based on a "closest match" algorithm.&#x20;

### Syntax:

```sql
SELECT * FROM table1 ASOF JOIN table2 
MATCH_CONDITION(table1.col1 <comparison_operator> table2.col1))
ON table1.col2 = table2.col2;
```

The comparison operator in the `MATCH_CONDITION` can be one out of - `<`, `>`, `<=`, `>=`. Similar to an inner join, an ASOF join first calculate the set of matching rows in the right table for each row in the left table based on the `ON` condition. But instead of returning all of these rows, the only one returned is the closest match (if one exists) based on the match condition. Note that the two columns in the `MATCH_CONDITION` should be of the same type.

The join condition in `ON` is mandatory and has to be a conjunction of equality comparisons (i.e., non-equi join conditions and clauses joined with `OR` aren't allowed). `ON true` can be used in case the join should only be performed using the `MATCH_CONDITION`.

## LEFT ASOF JOIN

A `LEFT ASOF JOIN` is similar to the `ASOF JOIN`, with the only difference being that all rows from the left table are returned, even those without a match in the right table with the unmatched rows being padded with `NULL` values (similar to the difference between an `INNER JOIN` and a `LEFT JOIN`).

### Syntax:

```sql
SELECT * FROM table1 LEFT ASOF JOIN table2 
MATCH_CONDITION(table1.col1 <comparison_operator> table2.col1))
ON table1.col2 = table2.col2;
```
