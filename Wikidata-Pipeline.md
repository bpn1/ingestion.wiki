The Wikdata pipeline describes the import of structured data from Wikidata. The import follows the guidelines of the [Structured Data Import](https://github.com/bpn1/ingestion/wiki/Structured-Data-Import). All relevant Jobs are provided below and sorted by their execution order. Notice it is assumed that Implisense is already imported.



# Normalization
## Import of the Wikidata dump
[WikiDataImport](https://github.com/bpn1/ingestion/blob/master/src/main/scala/de/hpi/ingestion/dataimport/wikidata/WikiDataImport.scala)
* Parse Wikidata JSON dump
* Convert parsed data to [Wikidata Entities](https://github.com/bpn1/ingestion/blob/master/src/main/scala/de/hpi/ingestion/dataimport/wikidata/models/WikiDataEntity.scala)
* Write Entities to Wikidata Table

## Tagging of Entities
[TagEntities](https://github.com/bpn1/ingestion/blob/master/src/main/scala/de/hpi/ingestion/dataimport/wikidata/TagEntities.scala)
* Reade Wikidata entities from the database
* Build tree of subclasses from provided Wikidata ids
* Tag every instance of a subclass in that tree with the matching tag
* Write this to column `instancetype` in the database

## Resolving of Entities
[ResolveEntities](https://github.com/bpn1/ingestion/blob/master/src/main/scala/de/hpi/ingestion/dataimport/wikidata/ResolveEntities.scala)
* read from Cassandra
* build map from WikiData ID to the corresponding label
* translate all values in `data` field (map) to their labels (except tagged entities)
* write translated data to 

## Transformation to Subject Scheme
[DataLakeImport](https://github.com/bpn1/ingestion/blob/master/src/main/scala/de/hpi/ingestion/dataimport/wikidata/WikiDataDataLakeImport.scala)
* read from Cassandra
* translate case class `WikiDataEntitiy` to `Subject`
* create new version
* write to Cassandra (tables `subject` and `version`)

## FindRelations
[Finde Relations](https://github.com/bpn1/ingestion/blob/master/src/main/scala/de/hpi/ingestion/dataimport/wikidata/FindRelations.scala)
* read from Cassandra
* build map that maps WikiData ID to subject UUID and label
* for each object that still contains WikiData IDs, add relations to corresponding `subject` entries
* translate all remaining WikiData IDs to corresponding labels
* create new version
* write to Cassandra

# Duplicate Detection
## Deduplication
[Deduplication](https://github.com/bpn1/ingestion/blob/master/src/main/scala/de/hpi/ingestion/deduplication/Deduplication.scala)
* Select configuration [File](https://github.com/bpn1/ingestion/blob/master/src/main/resources/configs/deduplication_wikidata.xml)

# Data Merge
## Merge Subjects and Subject Temp considering Duplicates
[Merging](https://github.com/bpn1/ingestion/blob/master/src/main/scala/de/hpi/ingestion/datamerge/Merging.scala)
## Connect Masternodes
[MasterConnecting](https://github.com/bpn1/ingestion/blob/master/src/main/scala/de/hpi/ingestion/datamerge/MasterConnecting.scala) 