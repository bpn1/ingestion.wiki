## Extend SparkJob Trait & set app name
```
object MySparkJob extends SparkJob {
	appName = "My Spark Job"
	// rest of the code
}
```

## Exclude `load` and `save` from scoverage
- these methods should **ONLY** contain the code connecting/loading/saving from/to the Cassandra/HDFS.
```
// $COVERAGE-OFF$
override def load(sc: SparkContext, args: Array[String]): List[RDD[Any]] = {
	// code
}

override def save(output: List[RDD[Any]], sc: SparkContext, args: Array[String]): Unit = {
	// code
}
// $COVERAGE-ON$
```


## Override methods
### load
- returns `List[RDD[Any]]` => input RDDs need to be cast to `RDD[Any]`
- use implicit conversion: `import de.hpi.ingestion.implicits.CollectionImplicits._`
- call `toAnyRDD()` on a List of RDDs
```
override def load(sc: SparkContext, args: Array[String]): List[RDD[Any]] = {
	val articles = sc.cassandraTable[ParsedWikipediaEntry](keyspace, tablename)
	List(articles).toAnyRDD()
}
```

### run
- call `fromAnyRDD[Class]()` on a List of `RDD[Any]` to cast **all** RDDs to `RDD[Class]`
- if your input consists of multiple RDDs containing different types you need to extract and cast them by hand
- output RDDs need to be cast to `RDD[Any]` and returned as `List[RDD[Any]]`
```
override def run(input: List[RDD[Any]], sc: SparkContext, args: Array[String] = Array[String]()): List[RDD[Any]] = {
	val articles = input.fromAnyRDD[ParsedWikipediaEntry]().head
	// do something with your input
	val outputArticles = ...
	List(outputArticles).toAnyRDD()
}
```

### save
- call `fromAnyRDD[Class]()` on a List of `RDD[Any]` to cast **all** RDDs to `RDD[Class]`
- save output to Cassandra or the HDFS
```
override def save(output: List[RDD[Any]], sc: SparkContext, args: Array[String]): Unit = {
	output
		.fromAnyRDD[ParsedWikipediaEntry]()
		.head
		.saveToCassandra(keyspace, tablename)
}
```