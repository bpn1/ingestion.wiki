# Structure
DBpediaRDD -> DataLakeImport -> Deduplikation

# Steps 
## DBpediaRDD
* Concatenate and clean DBpedia .ttl dumps
* Parse the created .ttl dump
* Convert to `case class DBpediaEntity`
* Write to Cassandra dbpedia table

## DataLakeImport
* Read from Cassandra
* Translate `case class DBpediaEntitiy` to `case class Subject`
* Create new Version
* Write Version and Subjects to Cassandra

## Deduplikation