### 1. Preparation
Start `spark-shell` by importing your package. For example:

`spark-shell --jars jars/DataLakeImport-assembly-1.0.jar`

### 2. Import your package

`import DataLake._`

Your case classes are known from now on.

### 3. Import Libs, especially datastax.spark.connector 
Start with `:paste`, paste all the following lines in and press `CTRL+D`.

```import org.apache.spark
import org.apache.spark._
import org.apache.spark.SparkContext
import org.apache.spark.SparkContext._
import org.apache.spark.SparkConf
import com.datastax.spark
import com.datastax.spark._
import com.datastax.spark.connector
import com.datastax.spark.connector._
import com.datastax.spark.connector.cql
import com.datastax.spark.connector.cql._
import com.datastax.spark.connector.cql.CassandraConnector
import com.datastax.spark.connector.cql.CassandraConnector._ 
```

### 4- Query the table yo are seeking for
`val subjects = sc.cassandraTable[Subject]("datalake","subject")`

### 5. Count the elements within
`subjects.count()`

### 6. Et voìla
`res0: Long = 859390 `