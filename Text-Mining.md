[Pipeline at Google Slides](https://docs.google.com/presentation/d/1KhNmbFrYCKe223mJjRMIJJ_CJPJX4Gk8sWdWcUwPlT4/edit?usp=sharing)

# Jobs

## Overview

## Preprocessing
![](todo)

<br></br>


### Wikipedia import
**WikipediaImport**
parses Wikipedia XML dump to Wikipedia Entries.

**TextParser**
parses all Wikipedia articles from Wikimarkup to raw text and extracts its links.

<br></br>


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

<br></br>


### Link analysis
**LinkCleaner**
removes dead links that do not point to an existing page.

**RedirectResolver**
resolves all redirects for each ParsedWikipediaEntry by replacing them with the pages they point to and writing the redirects to a cassandra table.

**LinkAnalysis**
groups link Aliases by page names and vice versa.

<br></br>


### Alias analysis
**CompanyLinkFilter**
removes all Wikipedia links with an alias that never points to a company.

**ReducedLinkAnalysis**
groups the links once on the aliases and once on the pages, removes dead links (no corresponding page) and saves them to the reduced links columns.

**LocalTrieBuilder**
creates a token based trie of a given list of aliases and serializes it to the filesystem.

**AliasTrieSearch**
finds all occurrences of the aliases in the given trie in all Wikipedia articles and writes them to the foundaliases column.

**LinkExtender**
extends Wikipedia articles with links of occurrences of aliases that were previously linked in the same article.

**AliasCounter**
counts Alias occurrences and merges them into previously extracted Aliases with their corresponding pages.

<br></br>


### Context analysis
**DocumentFrequencyCounter**
counts document frequencies over all articles.

**TermFrequencyCounter**
enriches articles with the term frequencies of the whole article (called context) and the term frequencies for all link contexts (called link contexts).

<br></br>


### Feature extraction
**CosineContextComparator**
calculates cosine similarity (context score) for every pair of link alias and page it may refer to. It combines it with the links score and entity score, which leads to a FeatureEntry.

**SecondOrderFeatureGenerator**
enriches page scores and cosine similarities of given FeatureEntries with their respective second order feature values.

<br></br>


## Classifier training
**ClassifierTraining**
trains a random forest classifier model with FeatureEntries and evaluates it using precision, recall and f-score.

<br></br>


## Named entity linking
**WikipediaReduction**
reduces ParsedWikipediaArticles to relevant attributes for NEL.

**ArticleTrieSearch**
finds trie aliases in NEL Articles using the trie and writes them to the same table.

**TextNEL**
classifies the trie aliases found in Articles by the ArticleTrieSearch and writes the positives as found entities to the same table.

**HtmlGenerator**
generates HTML from found links to named entities and their corresponding raw articles.

<br></br>


## Relation Extraction
**RelationSentenceParser**
parses all Sentences with at least two entities from every Wikipedia article and puts them into an RDD.

**RelationClassifier**
todo