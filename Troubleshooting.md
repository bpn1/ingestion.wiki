# Upload in HDFS schlägt fehl
## Checksum Exception beim Hochladen einer Datei
Die `<filename>.crc` Datei im lokalen Dateisystem löschen.


# Spark-Programm stürzt aufgrund von Speichermangel ab
* .cache bei Eingabedatei entfernen
* Bei einem shuffle-Operator (z.B. `groupBy`, `reduceBy`, `repartition`) den numPartitions-Parameter angeben/ vergrößern
  * => Mehr Partitionen => bessere Parallelisierung, bessere Speicheraufteilung
  * Anzahl der Partitionen kann via .numPartitions ausgelesen werden
* `--executor-memory 19G` als Parameter für `spark-submit` angeben
* `--conf spark.storage.memoryFraction=0.4` als Parameter (verringert den fürs Programm zur Verfügung stehenden Arbeitsspeicher, erhöht Cachespeicher)

# `cqlsh` verbindet sich nicht
* Host-Name als erstes Argument angeben: `cqlsh odin01`
* User-Name angeben: `cqlsh odin01 -u bp2016n1`

# Logs anschauen
`yarn logs -applicationId <applicationId>`

# Spark-Shell kann sich nicht verbinden
Error:
```
17/03/31 13:15:03 ERROR bonecp.PoolWatchThread: Error in trying to obtain a connection. Retrying in 7000ms
java.sql.SQLException: A read-only user or a user in a read-only database is not permitted to disable read-only mode on a connection.
```
Delete file `metastore_db/dbex.lck` in the current directory.

# Cassandra Timeout
https://github.com/bpn1/ingestion/issues/427

`--conf spark.cassandra.output.throughput_mb_per_sec=0.4` works for 23 executors.