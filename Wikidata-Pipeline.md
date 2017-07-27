The Wikdata pipeline describes the import of structured data from Wikidata. The import follows the guidelines of the [Structured Data Import](https://github.com/bpn1/ingestion/wiki/Structured-Data-Import). All relevant Jobs are provided below and sorted by their execution order. Notice it is assumed that Implisense is already imported.



# Normalization
1. [WikiDataImport](https://github.com/bpn1/ingestion/blob/master/src/main/scala/de/hpi/ingestion/dataimport/wikidata/WikiDataImport.scala)
2. [TagEntities](https://github.com/bpn1/ingestion/blob/master/src/main/scala/de/hpi/ingestion/dataimport/wikidata/TagEntities.scala)
3. [ResolveEntities](https://github.com/bpn1/ingestion/blob/master/src/main/scala/de/hpi/ingestion/dataimport/wikidata/ResolveEntities.scala)
4. [WikiDataDataLakeImport](https://github.com/bpn1/ingestion/blob/master/src/main/scala/de/hpi/ingestion/dataimport/wikidata/WikiDataDataLakeImport.scala)
5. [Finde Relations](https://github.com/bpn1/ingestion/blob/master/src/main/scala/de/hpi/ingestion/dataimport/wikidata/FindRelations.scala)

# Duplicate Detection
6. [Deduplication](https://github.com/bpn1/ingestion/blob/master/src/main/scala/de/hpi/ingestion/deduplication/Deduplication.scala)
 with config file [deduplication_wikidata.xml](https://github.com/bpn1/ingestion/blob/master/src/main/resources/configs/deduplication_wikidata.xml)

# Data Merge
7. [Merging](https://github.com/bpn1/ingestion/blob/master/src/main/scala/de/hpi/ingestion/datamerge/Merging.scala)
8. [MasterConnecting](https://github.com/bpn1/ingestion/blob/master/src/main/scala/de/hpi/ingestion/datamerge/MasterConnecting.scala)

***
 
Next step [DBpedia](https://github.com/bpn1/ingestion/wiki/DBpedia-Pipeline)