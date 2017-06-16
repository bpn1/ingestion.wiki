# On the ingestionvm
- stop the neo4j with `sudo service stop neo4j`
- go to `/home/jan.ehmueller/neodata/cooccurrences`
- delete the old database with `sudo rm -r /var/lib/neo4j/data/databases/cooccurrence.db/`
- import the new csv data with `sudo -u neo4j neo4j-admin import --mode=csv --database cooccurrence.db --nodes "nodeheader,cooc_nodes" --relationships "edgeheader,cooc_edges"`
  - you can concatenate multiple csv files for the node and edge import
- start the neo4j with `sudo service start neo4j`