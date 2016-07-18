# Run build<br>
  cd ~/StormFront<br>
  mvn -e package 2>&1 | tee compile<br>

# Start zookeeper services<br>
  cd to zookeeper-3.5.1-alpha install dir<br>
  bin/zkServer.sh start<br>
  bin/zkCli.sh<br>

# Edit apache-storm yaml
  vi ~/apache-storm-0.10.0/conf/storm.yaml<br>
  add:<br>
  storm.zookeeper.servers:<br>
   - "localhost"<br>
  storm.local.dir: "/tmp/storm-data/"<br>
  nimbus.host: "localhost"<br>
  supervisor.slots.ports:<br>
   - 6700<br>
   - 6701<br>
   - 6702<br
   - 6703<br>
  ui.port: 8081<br>

# Start apache-storm<br>
  cd to apache-storm-0.10.0 install dir<br>
  bin/storm nimbus<br>
  bin/storm supervisor<br>
  bin/storm ui<br>