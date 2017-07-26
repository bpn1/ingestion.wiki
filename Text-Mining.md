[Pipeline at Google Slides](https://docs.google.com/presentation/d/1KhNmbFrYCKe223mJjRMIJJ_CJPJX4Gk8sWdWcUwPlT4/edit?usp=sharing)

# Jobs

## Overview

## Preprocessing
![](todo)

### Wikipedia import
**WikipediaImport**
parses Wikipedia XML dump to Wikipedia Entries.

**TextParser**
parses all Wikipedia articles from Wikimarkup to raw text and extracts its links.

### Wikidata import
**WikidataImport**
parses the Wikidata JSON dump into Wikidata entities and imports them into the Cassandra.

**TagEntities**
builds the subclass hierarchy of selected Wikidata classes and tags every Wikidata entity, that is an instance of one of the subclasses, with the top level class.

**ResolveEntities**
resolves the Wikidata IDs in the properties of each Wikidata entity. Entities labeled with an instancetype in the TagEntities job are not resolved.

**WikidataDataLakeImport**
translates Wikidata entities into Subjects and writes them into a staging table.

**FindRelations**
finds Wikidata relations between subjects, translates the Wikidata ID relations into Subject UUID relations and replaces the Wikidata IDs with their names.

### Link analysis
**LinkCleaner**

**RedirectResolver**

**LinkAnalysis**

### Alias analysis
**CompanyLinkFilter**

**ReducedLinkAnalysis**

**LocalTrieBuilder**

**AliasTrieSearch**

**LinkExtender**

**AliasCounter**

### Context analysis
**DocumentFrequencyCounter**

**TermFrequencyCounter**

### Feature extraction
**CosineContextComparator**

**SecondOrderFeatureGenerator**

## Classifier training
**ClassifierTraining**


## Named entity linking

**WikipediaReduction**

**ArticleTrieSearch**

**TextNEL**

**HtmlGenerator**

## Relation Extraction