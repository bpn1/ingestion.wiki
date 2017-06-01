## Netty related completion error
- our project already had a Netty dependency (most likely a different version) which caused a weird compilation error
- check netty related files in the jar: `unzip -l companies.jar| grep netty`
- delete them: `zip -d companies.jar io/netty/\* META-INF/maven/io.netty/\* META-INF/io.netty.versions.properties`
- confirm that all of the netty files were removed

## SLF4J warning
- our project already had a SLF4J dependency which caused a warning about multiple bindings
- check slf4j related files: `unzip -l companies.jar | grep slf4j`
- delete them: `zip -d companies.jar org/slf4j/\* META-INF/maven/org.slf4j/\* lombok/extern/slf4j/\*`
- confirm that all of the slf4j files were removed

## Stanford CoreNLP compiler error
- our project already used a Core NLP jar which caused a compilation error due to multiple (or maybe different) implementations of the same classes
- we deleted all files from the companies.jar which were already in our core nlp jar: `unzip -l ../ingestion/lib/stanford-cornlp_withSimpleGerman.jar | grep -o "edu/stanford/nlp.*" | xargs zip -d companies.jar`