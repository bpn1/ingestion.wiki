The import of the Implisense data consist of the following ordered Jobs. The import follows the guidelines of the [Structured Data Import](https://github.com/bpn1/ingestion/wiki/Structured-Data-Import). Notice it is assumed Implisense is the first imported data source.

# Normalization
1. [ImplisenseParser](https://github.com/bpn1/implisense_files/blob/master/src/main/scala/de/hpi/ingestion/dataimport/implisense/ImplisenseParser.scala)
2. [ImplisenseDataLakeImport](https://github.com/bpn1/implisense_files/blob/master/src/main/scala/de/hpi/ingestion/dataimport/implisense/ImplisenseDataLakeImport.scala)

# Data Merge
3. [Merging](https://github.com/bpn1/ingestion/blob/master/src/main/scala/de/hpi/ingestion/datamerge/Merging.scala)

***
 
Next step [Wikidata](https://github.com/bpn1/ingestion/wiki/Wikidata-Pipeline)