The Wikdata pipeline describes the import of structured data from Wikidata. The import follows the guidelines of the [Structured Data Import](https://github.com/bpn1/ingestion/wiki/Structured-Data-Import). All relevant Jobs are provided below. Notice it is assumed that Implisense is already imported.

# Steps
1. [WikiDataRDD](##WikiDataRDD)
2. [TagEntities](##TagEntities)
3. [ResolveEntities](##ResolveEntities)
4. [DataLakeImport](##DataLakeImport)
5. [FindRelations](##FindRelations)

# Source
All relevant source files are located here: [WikiImport source](https://github.com/bpn1/ingestion/tree/master/WikiImport/src/main/scala)

# Steps
## WikiDataRDD
* Parse WikiData JSON dump
* convert to case class `WikiDataEntity`
* replace property IDs with their labels (make human readable)
* write to Cassandra (wikidata table)

## TagEntities
* read from Cassandra
* build subclass tree from provided starting WikiData IDs
* tag every instance of a subclass in that tree with the matching tag
* write this to column `instancetype` in Cassandra

## ResolveEntities
* read from Cassandra
* build map from WikiData ID to the corresponding label
* translate all values in `data` field (map) to their labels (except tagged entities)
* write translated data to Cassandra

## DataLakeImport
* read from Cassandra
* translate case class `WikiDataEntitiy` to `Subject`
* create new version
* write to Cassandra (tables `subject` and `version`)

## FindRelations
* read from Cassandra
* build map that maps WikiData ID to subject UUID and label
* for each object that still contains WikiData IDs, add relations to corresponding `subject` entries
* translate all remaining WikiData IDs to corresponding labels
* create new version
* write to Cassandra