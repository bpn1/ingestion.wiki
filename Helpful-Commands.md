### Applikation per Skript auf Spark ausführen

`spark.sh (local|yarn) MainClass /path/to/MyApp-assembly-1.0.jar`

### Applikation mit maximalen Ressourcen auf Spark ausführen

`time spark-submit --class MainClass --master yarn --deploy-mode cluster --executor-cores 4 --executor-memory 11060M --conf spark.executor.instances=8 /path/to/MyApp-assembly-1.0.jar`

### Überprüfen, ob Hadoop auf dem aktuellen Rechner & Benutzeraccount läuft
`jps`

### Spark-Output (Ordner mit .part-Dateien) gesammelt in Datei exportieren
`hdfs dfs -getmerge spark-output-folder localfile.csv`

### Nicht laufende Prozesse (Hadoop & Spark) auf dem gesamten Cluster starten
Von Odin starten: `/opt/start_cluster.sh`

### HDFS Web Interface
`http://bpn-odin:50070/dfshealth.html`

### Spark Web Interface
`http://bpn-odin:8080`

### Yarn/Hadoop Web Interface
`http://bpn-odin:8088`

### Airflow Web Interface
`http://bpn-odin:8045`

### Luigi Web Interface
`http://bpn-odin:8082`

### Jenkins Web Interface
`http://bpn-odin:4321`

### SBT Projekt bauen ohne Tests auszuführen
`sbt 'set test in assembly := {}' clean assembly`