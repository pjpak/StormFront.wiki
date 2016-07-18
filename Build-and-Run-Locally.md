# Run build<br>
  cd ~/StormFront<br>
  mvn -e package 2>&1 | tee compile<br>

# Start zookeeper services<br>
  cd to zookeeper-3.5.1-alpha install dir<br>
  bin/zkServer.sh start<br>
  bin/zkCli.sh<br>

# Start apache-storm<br>
  cd to apache-storm-0.10.0 install dir<br>
  bin/storm nimbus<br>
  bin/storm supervisor<br>
  bin/storm ui<br>

# Use browser
  http://localhost:8081