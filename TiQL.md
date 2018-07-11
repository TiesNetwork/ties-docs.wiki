TiQL is a SQL-like query language supported by Ties.DB clients. As of Alpha release TiQL only supports SELECT queries. Data modification queries are going to be added in future releases and should be made with API for now.

## Synopsis

```SQL
SELECT * | select_expression[::type], ...
FROM [keyspace_name.] table_name 
[WHERE filter_condition
   [AND filter_condition...] 
```

### select_expression

Sets the column to retrieve from each row in a comma separated list. At least one expression is required.

* `*` - Returns all column values
* `aggregate(arguments)` - Returns the selected column values and executes the aggregate to return a single result row. You can use the following [aggregates](https://docs.datastax.com/en/cql/3.3/cql/cql_reference/cqlSelect.html#cqlSelect__retrieving-aggregate-values): `COUNT()`, `MIN()`, `MAX()`, `SUM()`, `AVG()`.
* `function(arguments)` - Executes a [native Cassandra function](https://cassandra.apache.org/doc/latest/cql/functions.html) on each target value in the returned set.
* `::type` - you can specify Ties.DB type to cast the selection result to should there be any ambiguity.
The list of Ties.DB types:
    * `Boolean`: true | false
    * `Integer`: -2^31 -- 2^31-1
    * `Long`: -2^63 -- 2^63-1
    * `BigInt`: arbitrary precision integer
    * `Float`: IEEE-754 32bit single precision floating point
    * `Double`: IEEE-754 64bit double precision floating point
    * `Decimal`: arbitrary precision floating point number (exponent is up to 32bit, however)
    * `String`: UTF-8 encoded string
    * `Binary`: binary blob
    * `Time`: number of milliseconds since 2001-01-01UTC, 64bit
    * `Duration`: time span, number of months, and seconds.

### AS alias

Replaces the column name in the result set to the alias name.

```SQL
column_name AS alias
```

### filter_condition

A logical expression. Ties.DB returns only those rows that return true for each relation. A relation can consist of:
```SQL
column_name operator term
| column_name IN ( term , term [,  term ] . . .]
```

### operator
The logical symbol that specifies the relationship between the two sides of the relation. Casandra supports the following operators:

`= | < | > | <= | >=`

### term

* a constant: string, number, uuid, boolean, hex
* a function