The pipeline describes the import of the DBpedia data and follows the guidelines of the [Structured Data Import](https://github.com/bpn1/ingestion/wiki/Structured-Data-Import). All relevant Jobs are provided below and sorted by their execution order. Notice it is assumed that Implisense and Wikidata are already imported.

# Normalization
1. [DBpediaImport](https://github.com/bpn1/ingestion/blob/master/src/main/scala/de/hpi/ingestion/dataimport/dbpedia/DBpediaImport.scala)
2. [DBpediaDataLakeImport](https://github.com/bpn1/ingestion/blob/master/src/main/scala/de/hpi/ingestion/dataimport/dbpedia/DBpediaDataLakeImport.scala)
3. [DBpediaRelationParser](https://github.com/bpn1/ingestion/blob/master/src/main/scala/de/hpi/ingestion/dataimport/dbpedia/DBpediaRelationParser.scala)
4. [DBpediaRelationImport](https://github.com/bpn1/ingestion/blob/master/src/main/scala/de/hpi/ingestion/dataimport/dbpedia/DBpediaRelationImport.scala)

# Duplicate Detection
5. [Deduplication](https://github.com/bpn1/ingestion/blob/master/src/main/scala/de/hpi/ingestion/deduplication/Deduplication.scala) with config file [deduplication_dbpedia.xml](https://github.com/bpn1/ingestion/blob/master/src/main/resources/configs/deduplication_dbpedia.xml)

# Data Merge
6. [Merging](https://github.com/bpn1/ingestion/blob/master/src/main/scala/de/hpi/ingestion/datamerge/Merging.scala)
7. [MasterConnecting](https://github.com/bpn1/ingestion/blob/master/src/main/scala/de/hpi/ingestion/datamerge/MasterConnecting.scala)

***

Next step [Kompass](https://github.com/bpn1/ingestion/wiki/Kompass-Pipeline)