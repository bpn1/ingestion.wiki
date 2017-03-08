### Execute application on Spark with script
```
spark.sh (local|yarn) MainClass num_nodes_to_use /path/to/MyApp-assembly-1.0.jar
with 0 < num_nodes_to_use < 9
```

### Check cluster status (Cloudera Manager)
http://sopedu.hpi.uni-potsdam.de:7180/

### Spark History Server
http://sopedu.hpi.uni-potsdam.de:18080/

### Export Spark-Output (folder with .part-files) to file
`hdfs dfs -getmerge spark-output-folder localfile.csv`

### Yarn/Hadoop Web Interface
http://sopedu.hpi.uni-potsdam.de:8088/

### Jenkins Web Interface
[http://bpn-odin:4321](http://bpn-odin:4321)

### Luigi Web Interface (currently not in use)
`http://bpn-odin:8082`

### Check Yarn logs of your application
`yarn logs -applicationId <application ID>`
  - you get the application ID from the Hadoop Web Interface

### Build SBT project without running tests
`sbt 'set test in assembly := {}' clean assembly`

### 


#### Ports
sopedu -> bpn-odin: 55555

fb13-bp2016n1 -> bpn-odin: 44444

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
