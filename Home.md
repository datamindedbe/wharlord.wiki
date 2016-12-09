# Drunken Data Quality (DDQ)

The core concepts in DDQ are *checks*, *constraints*, *reporters* and the *runner*. 

A check contains a set of constraints for one data frame. Each constraint checks a specific property related to data quality on this data frame. By passing a set of checks to a runner, it executes them and hands them over to a set of reporters.

## Table of Contents

* [Checks](#checks)
* [Constraints](#constraints)
  * [Column Constraints](#column-constraints)
    * [Generic](#generic)
    * [Generic Conditional](#generic-conditional)
    * [Null](#null)
    * [Non\-Null](#non-null)
    * [Regex](#regex)
    * [Value Set](#value-set)
    * [Date Format](#date-format)
    * [Type Conversion](#type-conversion)
  * [Table Constraints](#table-constraints)
    * [Number of Rows](#number-of-rows)
    * [Unique Key](#unique-key)
  * [Relationship Constraints](#relationship-constraints)
    * [Foreign Key](#foreign-key)
    * [Joinability](#joinability)
    * [Functional Dependency](#functional-dependency)
* [Running and Reporting](#running-and-reporting)
  * [Console Reporter](#console-reporter)
  * [Markdown Reporter](#markdown-reporter)
  * [Zeppelin Reporter](#zeppelin-reporter)
  * [Log4j Reporter](#log4j-reporter)

## Checks

To create a check, it is sufficient to specify the data frame you would like to work with.

```scala
Check(dataFrame: DataFrame)
```

There are more options available for advanced users:

- You can specify a display name, which will be used instead of the default string representation in reports. 
- Also you can select a cache method (default is `MEMORY_ONLY`). Caching the data frame makes sense if you execute a lot of different checks on it and it is not cached already. If you don't want to cache, pass `None`. 
- If required, you can specify a set of constraints upfront, if you don't want to add them using the fluent interface.
- Also it is possible to pick an ID instead of a randomly generated one. The ID is used in sophisticated reporters to identify a check. Don't change it if you don't need to.

```scala
Check(
  dataFrame: DataFrame,
  displayName: Option[String] = Option.empty,
  cacheMethod: Option[StorageLevel] = Check.defaultCacheMethod,
  constraints: Seq[Constraint] = Seq.empty,
  id: String = UUID.randomUUID.toString
)
```

## Constraints

A check offers multiple constraints to verify. You can add them using a fluent interface.

### Column Constraints

#### Generic

Check whether the given constraint is satisfied. You may provide a constraint as a SQL string or a `Column` instance.

##### Signature

```scala
def satisfies(constraint: String): Check
def satisfies(constraint: Column): Check
```

##### Example

```scala
Check(customers).satisfies("age > 0")
Check(customers).satisfies(customers("age") > 0)
```

#### Generic Conditional

Check whether the given conditional constraint is satisfied. Be aware that it might cause problems with null values, as `A -> B` gets translated to `!A || B` and comparing `null` to anything will always yield `false`.

##### Signature

```scala
def satisfies(conditional: (Column, Column)): Check
```

##### Example

```scala
Check(customers).satisfies(customers("age") > 50 -> customers("seniority") === "high")
```

#### Null

Check whether the column with the given name contains only null values.

##### Signature

```scala
def isAlwaysNull(columnName: String): Check
```

##### Example

```scala
Check(customers).isAlwaysNull("complaint")
```

#### Non-Null

Check whether the column with the given name contains no null values.

##### Signature

```scala
def isNeverNull(columnName: String): Check
```

##### Example

```scala
Check(customers).isNeverNull("age")
```

#### Regex

Check whether the column with the given name is always matching the specified regular expression.

##### Signature

```scala
def isMatchingRegex(columnName: String, regex: String): Check
```

##### Example

```scala
Check("customers").isMatchingRegex("email", "^[A-Z0-9._%+-]+@[A-Z0-9.-]+\\.[A-Z]{2,6}$")
```

#### Value Set

Check whether the column with the given name is always any of the specified values.

##### Signature

```scala
def isAnyOf(columnName: String, allowed: Set[Any]): Check
```

##### Example

```scala
Check(customers).isAnyOf("gender", Set("m", "f"))
```

#### Date Format

Check whether the column with the given name can be converted to a date using the specified date format.

##### Signature

```scala
def isFormattedAsDate(columnName: String, dateFormat: SimpleDateFormat): Check
```

##### Example

```scala
Check(contracts).isFormattedAsDate("signatureDate", new SimpleDateFormat("yyyy-MM-dd"))
```

#### Type Conversion

Check whether the column with the given name can be converted to the given type.

##### Signature

```scala
def isConvertibleTo(columnName: String, targetType: DataType): Check
```

##### Example

```scala
Check(transactions).isConveritbleTo("amount", DoubleType)
```
### Table Constraints

#### Number of Rows

Check whether the table has exactly the given number of rows.

##### Signature

```scala
def hasNumRows(expected: (Column) -> Column): Check
```

##### Example

```scala
Check(clicks).hasNumRows(_ > 10)
```

#### Unique Key

Check whether the given columns are a unique key for this table.

##### Signature

```scala
def hasUniqueKey(columnName: String, columnNames: String*): Check
```

##### Example

```scala
Check(connections).hasUniqueKey("time", "thread")
```

### Relationship Constraints

#### Foreign Key

Check whether the columns with the given names define a foreign key to the specified reference table. Note that a foreign key needs to be a unique key in the reference table, which will also be checked.

##### Signature

```scala
def hasForeignKey(referenceTable: DataFrame, keyMap: (String, String), keyMaps: (String, String)*): Check
```

##### Example

```scala
Check(contracts).hasForeignKey(customers, "customerId" -> "id")
```

#### Joinability

Check whether a join between this table and the given reference table returns any results. It will also output a percentage of matching keys between the base and the reference table.

##### Signature

```scala
def isJoinableWith(referenceTable: DataFrame, keyMap: (String, String), keyMaps: (String, String)*): Check
```

##### Example

```scala
Check(contracts).isJoinableWith(customers, "customerId" -> "id")
```

#### Functional Dependency

Check whether the columns in the dependent set have a functional dependency on the determinant set. This can be used to check a "foreign key" relationship in a denormalized table.

##### Signature

```scala
def hasFunctionalDependency(determinantSet: Seq[String], dependentSet: Seq[String]): Check
```

##### Example

```scala
Check(records).hasFunctionalDependency(Seq("artist.id"), Seq("artist.name", "artist.country"))
```

## Running and Reporting

In order to run a set of constraints, just execute the `run` method on the check. You can pass a list of reporters as well. If no reporter is passed, it will report to the console output stream using a console reporter.

```scala
def run(reporters: Reporter*): CheckResult
```

In order to report one or multiple check results to one or multiple reporters, use the `Runner` object. The runner will then execute all checks, report the results to all reporters, and return all results in a programmatic way so you can use it for other purposes (e.g. unit testing).

```scala
val check1: Check = ???
val check2: Check = ???
val reporter1: Reporter = ???
val reporter2: Reporter = ???
val result = Runner.run(Seq(check1, check2), Seq(reporter1, reporter2)
```

### Console Reporter

The console reporter is a simple reporter meant for interactive usage (e.g. on the Spark shell). It prints checks and constraint results to the specified print stream, coloured by ANSI terminal markup.

```scala
ConsoleReporter(
  stream: PrintStream = Console.out
)
```

### Markdown Reporter

The markdown reporter is another simple reporter suitable for both, interactive and non-interactive usage. It prints the constraint results to the specified print stream in markdown layout. If you want to store the markdown file, you can wrap a ```FileOutputStream``` into a ```PrintStream```.

```scala
MarkdownReporter(stream: PrintStream)
```

### Zeppelin Reporter

The Zeppelin reporter can be used to show the results in a [Zeppelin](https://zeppelin.incubator.apache.org/) notebook note. Make sure to use exactly one `ZeppelinReporter` instance per note.

![image](https://cloud.githubusercontent.com/assets/3427394/14220631/a1deaa02-f861-11e5-85c5-30912492e15d.png)

If you are using `%pyspark`, you need to pass the `ZeppelinContext` (`z`) to the `ZeppelinReporter`. Example:

```python
%pyspark
from pyddq.core import Check
from pyddq.reporters import ZeppelinReporter

df = sqlContext.createDataFrame([(1, "a"), (1, None), (3, "c")])
check = Check(df)
reporter = ZeppelinReporter(z)
check.hasUniqueKey("_1", "_2").isNeverNull("_1").run([reporter])
```

### Log4j Reporter

The log4j reporter is more sophisticated. It serializes all available information about the check, the constraints and the results into a JSON string and logs it to the specified logger using the specified level.

```scala
Log4jReporter(
  logger: Logger = org.apache.log4j.Logger.getLogger("DDQ"), 
  logLevel: Level = org.apache.log4j.Level.INFO
)
```

If you want to collect, parse, evaluate and visualize the results, the ELK stack might be a good fit. Please refer to the [reporting showcase](https://github.com/FRosner/drunken-data-quality/wiki/Reporting-Showcase) for an example setup.