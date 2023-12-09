### Cursus - CursusDB Cluster
**.cursusconfig**

A .cursusconfig yaml file is created when a Cluster is started for the first time.  A cluster will ask you to setup an initial database user, a shared key for data encryption at which point you will then get your .cursusconfig file.


```
# nodes are where your cluster will query for data.
nodes:
    - 0.0.0.0:7682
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
# Encoded shared key
key: QyjlGfs+AMjvqJd/ovUUA1mBZ3yEq72y8xBQw94a96k=
# Encoded database users
users:
    - YWxleA==:7V8VGHNwVTVC7EktlWS8V3kS/xkLvRg/oODmOeIukDY=
# Default reader size is 2mb.  This is the max size of a response the cluster can get back per node.
node-reader-size: 2097152
```