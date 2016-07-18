cd ~/StormFront
mvn -e package 2>&1 | tee compile

cd zookeeper-3.5.1-alpha install dir
1. bin/zkServer.sh start
2. bin/zkCli.sh