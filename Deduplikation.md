# Structure
Import -> Data Scrumming -> Data enrichment -> Partitioning -> Similarity Measurements

# Steps
## Import
* Import new Data in Cassandra
* Implement `translateToSubject` method for the Data 
* Translate Data to Subject using `abstract DataLakeImport`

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
Partitioning on different possible features
* Name aliases
* Geolocation
* Ids
* Industry
* People

# 