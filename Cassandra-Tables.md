Table setup: [cassandra.cql](https://github.com/bpn1/ingestion/blob/master/cassandra.cql)

# Keyspaces, types and tables
## datalake
### Types
```
version
subject
candidate
blockstats
```

### Tables
```
subject
subject_temp
subject_dbpedia
subject_wikidata
subject_implisense
version
object
blockingstats
duplicates
versiondiff
```
<br></br>


## wikidumps
Contains all tables for the text mining pipeline.

### Types
```
link
entitylink
multifeature
precisionrecalldatatuple
triealias
extendedlink
```

### Tables
```
parsedwikipedia
parsedwikipedia_backup
wikipedia
wikipedialinks
wikipediapages
wikipediadocfreq
wikipediasentences
featureentries
featureentrieswithsof
sim_measure_stats
linkedarticles
wikipediacooccurrences
spiegel
wikipedianel
redirects
wikipediaarticlecount
spiegelfeatureentries
articletfidf
dbpediarelations
wikidata
dbpedia
```
<br></br>


## evaluation
### Types
```
version
precisionrecalldatatuple
subject
candidate
```

### Tables
```
goldstandard
subject_dbpedia
subject_wikidata
sim_measure_stats
version
dbpedia_wikidata_duplicates
dbpedia_wikidata_deduplication_only_uuid
featureentries
```