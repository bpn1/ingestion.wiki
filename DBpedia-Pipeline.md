# Structure
DBpediaRDD -> Deduplikation -> DataLakeImport

# Steps 
## DBpediaRDD
* Concatenate and clean DBpedia .ttl dumps
* Parse the created .ttl dump
* Convert to `case class DBpediaEntity`
* Write to Cassandra dbpedia table

## Deduplikation
* Read DBpediaEntities from Cassandra
* Read Subjects from Cassandra
* Join RDDs on `sameAs.wikidata:Qxxxxx` or `wikipageId`
* Write to Cassandra

## DataLakeImport
* Read from Cassandra
* Translate `case class DBpediaEntitiy` to `case class Subject`
* Create new Version
* Write Version and Subjects to Cassandra