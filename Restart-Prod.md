# To restart PROD redeploy the jar

cd ~/StormFront<br>
~/bin/apache-storm-0.10.1/bin/storm -c nimbus.host=52.32.255.112 jar PubSubHub/target/PubSubHub-0.10.10-jar-with-dependencies.jar com.DFM.StormFront.PubSubHub.Storm.Topology.PubSubHubTopology -mode storm -loc live