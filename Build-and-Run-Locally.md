# Run build<br>
  cd ~/StormFront<br>
  mvn -e package 2>&1 | tee compile<br>

# Start redis
  cd to redis installdir/src<br>
  redis-server<br>
 
# Start zookeeper services<br>
  cd to zookeeper-3.5.1-alpha install_dir<br>
  bin/zkServer.sh start<br>
  bin/zkCli.sh<br>

# Start apache-storm<br>
  cd to apache-storm-0.10.0 install dir<br>
  bin/storm nimbus<br>
  bin/storm supervisor<br>
  bin/storm ui<br>

# Use browser
  http://localhost:8081

# Start storm process<br>
  cd ~/StormFront<br>

  ~/bin/apache-storm-0.10.1/bin/storm jar PubSubHub/target/PubSubHub-0.10.10-jar-with-dependencies.jar com.DFM.StormFront.PubSubHub.Storm.Topology.PubSubHubTopology -mode storm -loc local<br>

  ~/bin/apache-storm-0.10.1/bin/storm jar PubSubHub/target/PubSubHub-0.10.10-jar-with-dependencies.jar com.DFM.StormFront.PubSubHub.Storm.Topology.PubSubHubTopology -mode storm -loc dev -pubsearch publishers:AP:AP-Online-National-News<br>

# For running against dev, confirm articles are moving into WP by logging into dash:<br>

https://twincities.dfmdev.com/wp-admin/index.php