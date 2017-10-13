### Execute application on Spark with script
Use the `spark.sh` script to start a Spark job or a job pipeline.
Examples:
```
spark.sh -m yarn -c de.hpi.ingestion.deduplication.Deduplication -e 20 ingestion_master.jar deduplication_kompass.xml
spark.sh -m shell -e 4 ingestion_master.jar
```
For an explanation of all options use `spark.sh -h`.

### Check cluster status (Cloudera Manager)
http://sopedu.hpi.uni-potsdam.de:7180/

### Spark History Server
http://sopedu.hpi.uni-potsdam.de:18080/

### Export Spark-Output (folder with .part-files) to file
`hdfs dfs -getmerge spark-output-folder localfile.csv`

### Yarn/Hadoop Web Interface
http://sopedu.hpi.uni-potsdam.de:8088/

### Jenkins Web Interface
https://hpi.de/naumann/sites/ingestion/jenkins/

### Luigi Web Interface (currently not in use)
https://hpi.de/naumann/sites/ingestion/luigi/

### Check Yarn logs of your application
`yarn logs -applicationId <application ID>`
  - you get the application ID from the Hadoop Web Interface

### other sopedu links
Zeppelin: http://sopedu.hpi.uni-potsdam.de:58080/

HDFS Health: http://sopedu.hpi.uni-potsdam.de:50070

# SSH commands
### mount bpn-odin on sopedu
```
ssh <hpi username>@141.89.225.148 -fN -L 55555:172.20.21.10:22
sshfs -p 55555 hadoop@localhost:</path/on/bpn-odin> /home/bp2016n1/bpn-odin
```

Log in with the password of bpn-odin.

### Jenkins/Nginx tunneling
```
ssh jan.ehmueller@141.89.225.148 -L 50022:172.20.21.11:22 -fN
ssh hadoop@localhost -p 50022 -L 5432:localhost:5432 -fN
```