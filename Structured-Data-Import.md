# Steps
The import of a structured data source consist of three distinct steps.

1. [Normalization](https://github.com/bpn1/ingestion/wiki/Normalization)
2. [Duplicate Detection](https://github.com/bpn1/ingestion/wiki/Duplicate-Detection)
3. [Data Merging](https://github.com/bpn1/ingestion/wiki/Data-Merging)

The result of the successive execution of all steps is then written to the 'subject' Table.

# Data Sources
The pipeline for each data sources can be found here:
1. [Implisense](https://github.com/bpn1/ingestion/wiki/Implisense-Pipeline)
2. [Wikidata](https://github.com/bpn1/ingestion/wiki/WikiData-Pipeline)
3. [DBpedia](https://github.com/bpn1/ingestion/wiki/DBpedia-Pipeline)
4. [Kompass](https://github.com/bpn1/ingestion/wiki/Kompass-Pipeline)

# companies.jar
This jar is needed for compilation. It is used for the transformation of new datasources into subjects (legal form extraction). It can be downloaded from `/home/bp2016n1/jars/companies.jar` on `sopedu`.


***

Unstructured Data Import is documented [here](https://github.com/bpn1/ingestion/wiki/Text-Mining)