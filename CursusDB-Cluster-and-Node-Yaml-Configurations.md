**# OLD REFER TO CURSUSDB DOCS**
**# https://cursusdb.com/documentation**


### Cursus - CursusDB Cluster
**.cursusconfig**

A .cursusconfig yaml file is created when a Cluster is started for the first time.  A cluster will ask you to setup an initial database user, a shared key for data encryption at which point you will then get your .cursusconfig file.


```
# nodes are where your cluster will query for data.
nodes:
    - host: 0.0.0.0
      port: 7682
      replicas: # node replicas
      - host: 0.0.0.0
        port: 7683
# host is your cluster host, default is 0.0.0.0, shouldn't be changed really
host: 0.0.0.0
# tls-node is the cluster connecting to nodes via TLS?
tls-node: false
# location to clusters tls cert
tls-cert: ""
# location to tls key
tls-key: ""
# tls activated for cluster?
tls: false
# cluster port
port: 7681
# max log file lines.  Default is 1000 lines and then the log file will clear/truncate
log-max-lines: 1000
# Encoded shared key
key: QyjlGfs+AMjvqJd/ovUUA1mBZ3yEq72y8xBQw94a96k=
# Encoded database users
users:
    - YWxleA==:7V8VGHNwVTVC7EktlWS8V3kS/xkLvRg/oODmOeIukDY=
# Default reader size is 2mb.  This is the max size of a response the cluster can get back per node.
node-reader-size: 2097152
# Join all node responses
join-responses: true
# log to file ?
logging: false
```

### Curode - CursusDB Cluster Node
**.curodeconfig**

A .curodeconfig yaml file is created when a Node is started for the first time.  A node will ask you to provide the shared key you setup on the cluster.  Mind you every node must share the same key, so make you sure you enter it right.

```
# replicas for node
replicas:
  - host: 0.0.0.0
    port: 7683
# tls cert node will use
tls-cert: ""
# tls key node will use
tls-key: ""
# node host default is 0.0.0.0, shouldn't be changed really
host: 0.0.0.0
# is node using tls?
tls: false
# default node port, mind you --port can be used as well
port: 7682
# setup key for node
key: QyjlGfs+AMjvqJd/ovUUA1mBZ3yEq72y8xBQw94a96k=
# max memory use the node will consume.  Mind you when a node is running data is stored in-memory.  Default is 10GB
max-memory: 10240
# max log file lines.  Default is 1000 lines and then the log file will clear/truncate
log-max-lines: 1000
# log to file ?
logging: false
```
