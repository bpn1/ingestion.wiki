The import of a structured data source consist of three distinct steps.

1. [Normalization](https://github.com/bpn1/ingestion/wiki/Normalization)
2. [Duplicate Detection](https://github.com/bpn1/ingestion/wiki/Duplicate-Detection)
3. [Data Merging](https://github.com/bpn1/ingestion/wiki/Data-Merging)

The result of the successive execution of all steps is then written to the 'subject' Table.

# Data Sources
The pipeline for each data sources can be found here:
1. Implisense
2. Wikidata
3. DBpedia
4. Kompass