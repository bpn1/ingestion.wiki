# Upload in HDFS schlägt fehl
* Mit `jps` testen, ob Hadoop-Prozesse noch laufen (Ausgabe muss mehr als nur eine Zeile enthalten)
* Falls nicht, Startskript ausführen: `/opt/start_cluster.sh` (startet Hadoop & Spark auf allen Hosts, auf denen es gerade nicht läuft)
* SafeMode deaktivieren (mit `hdfs dfsadmin -safemode leave`)

## Checksum Exception beim Hochladen einer Datei
Die `<filename>.crc` Datei im lokalen Dateisystem löschen.

# `spark-submit` bricht ab
## kann nicht nach `/srv/spark/tmp` (o.ä.) schreiben
* Also Nutzer `hadoop` einloggen (z.B. per `su hadoop`), um den Befehl zu starten

## Verbindungsfehler (z.B. mit HDFS)
* jps & Startskript (s.o.)

# Spark-Programm stürzt aufgrund von Speichermangel ab
* .cache bei Eingabedatei entfernen
* Bei einem shuffle-Operator (z.B. `groupBy`, `reduceBy`, `repartition`) den numPartitions-Parameter angeben/ vergrößern
  * => Mehr Partitionen => bessere Parallelisierung, bessere Speicheraufteilung
  * Anzahl der Partitionen kann via .numPartitions ausgelesen werden
* `--executor-memory 11060M` als Parameter für `spark-submit` angeben
* `--conf spark.storage.memoryFraction=0.4` als Parameter (verringert den fürs Programm zur Verfügung stehenden Arbeitsspeicher, erhöht Cachespeicher)

# `cqlsh` verbindet sich nicht
* Host-Name als erstes Argument angeben: `cqlsh bpn-loki`
* Cassandra läuft aufgrund der erhöhten Last auf durch den Spark-Driver (Hauptapplikationskomponente) nicht auf `bpn-odin`

# Logs anschauen
`ssh hadoop@<hostname> "cat $HLOGS/userlogs/application_<application_id>/container*/stderr"`