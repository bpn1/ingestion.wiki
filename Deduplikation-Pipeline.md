# Structure
Data Scrumming -> Data enrichment -> Partitioning -> Similarity Measurements

# Steps
## Data Scrumming
Normalization of attributes
* Currency
* Legal form
* ...

## Data enrichment
* Geolocation detection
* Generic alias generation on basis of the company name
* ...

## Partitioning

###Attributes
Partitioning on different possible features

1. Sector/Industry
2. Geolocation
3. Name aliases
4. Ids
5. (People)

###Conventions
- Every Classifiers gets its own files
- All Classifiers are in one dedicated dir & can be integrated in our system just by giving them into that dir
- For every import source we will have a JSON/XML File with an info for every attribute like `{attributekey}:{Classifier}:{ImportSpecificConfidence}`

## Similarity Measurements
* Pairwise comparing