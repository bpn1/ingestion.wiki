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

# Cassandra Node ist down/will nicht starten
Auf einem laufenden Knoten `nodetool status -r` ausführen. Knoten mit DN als Status sind down.
Mit einen nicht erreichbaren Knoten per ssh verbinden und folgende Schritte probieren.

## Cassandra service neu starten
Mit `service cassandra status` Status des Service checken.

### inactive (dead)
Mit `sudo service cassandra start` Service starten. Danach mit `nodetool status` checken, ob der Knoten sich mit dem Cluster verbinden konnte.

Wenn das Cluster aufgelistet wird und er Knoten selbst als Status `UN` hat, dann ist er wieder up.

Wenn `Error: The node does not have system_traces yet, probably still bootstrapping` auch noch nach einiger Zeit kommt, dann schafft Cassandra es nicht, sich ordentlich zu starten bzw. verbinden. Service mit `sudo cassandra stop service` stoppen und mit `ps aux | grep cassandra` gucken, ob der Daemon noch läuft. Wenn ja, dann mit `sudo pkill -f CassandraDaemon` töten. Dann per `sudo service cassandra start` Service wieder starten und mit `nodetool status` checken, ob der Knoten wieder läuft.

### active (running)
Mit `nodetool status` gucken, ob der Knoten das Cluster erreicht. Wenn `Error: The node does not have system_traces yet, probably still bootstrapping` kommt, dann den Schritten in **active (exited)** folgen.
Wenn `nodetool: Failed to connect to '127.0.0.1:7199' - ConnectException: 'Connection refused (Connection refused)'.` kommt dann `sudo service cassandra force-reload` ausführen und dann per 'nodetool status' gucken ob sich der Knoten verbinden kann (und eventuell die Bootstrapping Fehlermeldung kommt).

Wenn auch nach dem Töten des Daemons der Service nicht ordentlich starten und sich mit dem Cluster verbindet, dann `sudo cassandra` ausführen und Finger kreuzen. Wenn das Skript am Ende als letzte Zeile `INFO  HH:MM:SS No gossip backlog; proceeding` anzeigt, dann ist Cassandra erfolgreich gestartet und man kommt mit Enter in die Bash zurück. Wenn `ERROR HH:MM:SS Port already in use: 7199; nested exception is: java.net.BindException: Address already in use (Bind failed)` kommt, dann den Daemon töten und Service erneut starten.

### active (exited)
Der Service startet (und/oder beendet) sich nicht ordentlich. Mit `ps aux | grep cassandra` gucken, ob der Daemon noch läuft. Wenn ja, dann mit `sudo pkill -f CassandraDaemon` töten. Dann per `sudo service cassandra start` Service wieder starten und mit `nodetool status` checken, ob der Knoten wieder läuft.