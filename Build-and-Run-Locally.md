# Run build<br>
  cd ~/StormFront<br>
  mvn -e package 2>&1 | tee compile<br>

# Start zookeeper services<br>
  cd to zookeeper-3.5.1-alpha install dir<br>
  bin/zkServer.sh start<br>
  bin/zkCli.sh<br>