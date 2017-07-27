The Kompass pipeline describes the import of structured data from Wikidata. The import follows the guidelines of the [Structured Data Import](https://github.com/bpn1/ingestion/wiki/Structured-Data-Import). All relevant Jobs are provided below and sorted by their execution order. Notice it is assumed that Implisense is already imported.

# Normalization
1. [KompassParse](https://github.com/bpn1/ingestion/blob/master/src/main/scala/de/hpi/ingestion/dataimport/kompass/KompassImport.scala)
2. [KompassDataLakeImport](https://github.com/bpn1/ingestion/blob/master/src/main/scala/de/hpi/ingestion/dataimport/kompass/KompassDataLakeImport.scala)

# Duplicate Detection
3. [Deduplication](https://github.com/bpn1/ingestion/blob/master/src/main/scala/de/hpi/ingestion/deduplication/Deduplication.scala) with config file [deduplication_kompass.xml](https://github.com/bpn1/ingestion/blob/master/src/main/resources/configs/deduplication_kompass.xml)

# Data Merge
4. [Merging](https://github.com/bpn1/ingestion/blob/master/src/main/scala/de/hpi/ingestion/datamerge/Merging.scala)
5. [MasterConnecting](https://github.com/bpn1/ingestion/blob/master/src/main/scala/de/hpi/ingestion/datamerge/MasterConnecting.scala)

***

Back to [Structured Data Import](https://github.com/bpn1/ingestion/wiki/Structured-Data-Import)