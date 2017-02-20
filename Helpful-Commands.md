### Applikation per Skript auf Spark ausführen

`spark.sh (local|yarn) MainClass /path/to/MyApp-assembly-1.0.jar`

#### Für das sopedu cluster
`spark.sh (local|yarn) MainClass num_nodes_to_use /path/to/MyApp-assembly-1.0.jar`

wobei `0 < num_nodes_to_use < 9`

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

### Luigi Web Interface
`http://bpn-odin:8082`

### Jenkins Web Interface
`http://bpn-odin:4321`

### SBT Projekt bauen ohne Tests auszuführen
`sbt 'set test in assembly := {}' clean assembly`

### bpn-odin auf sopedu mounten
`ssh <hpi username>@141.89.225.148 -fN -L 55555:172.20.21.10:22`

`sshfs -p 55555 hadoop@localhost:</path/on/bpn-odin> /home/bp2016n1/bpn-odin`

Mit dem Passwort von bpn-odin einloggen.

#### Ports
sopedu -> bpn-odin: 55555

fb13-bp2016n1 -> bpn-odin: 44444

### sopedu Links
History Server: http://sopedu.hpi.uni-potsdam.de:18080/

Cloudera Manager: http://sopedu.hpi.uni-potsdam.de:7180/

Hadoop Interface: http://sopedu.hpi.uni-potsdam.de:8088/

Zeppelin: http://sopedu.hpi.uni-potsdam.de:58080/

HDFS Health: http://sopedu.hpi.uni-potsdam.de:50070