cd into your dev folder and:<br>
git clone git@github.com:mjacobsen4DFM/StormFront.git<br>

# Edit apache-storm yaml. Note wiki formatting changing "-" char, use Edit button to view.
  vi ~/apache-storm-0.10.0/conf/storm.yaml<br>

  ADD THE FOLLOWING:<br>

  storm.zookeeper.servers:<br>
  - "localhost"<br>
  storm.local.dir: "/tmp/storm-data/"<br>
  nimbus.host: "localhost"<br>
  supervisor.slots.ports:<br>
   - 6700<br>
   - 6701<br>
   - 6702<br>
   - 6703<br>
  ui.port: 8081<br>