# **PRETTY OLD REFER TO CURSUSDB DOCS - https://cursusdb.com/documentation**

In this wiki you will learn how to host CursusDB on a cloud VM instance.  We will start with setting up a cluster, then a node all within the same cloud VM.  For large production applications I'd recommend you have multiple nodes across many VMs.  There will be another wiki for that but truly you just add more nodes to your yaml file within your **.cursusconfig** and you're good to go.  Every node is limited to their configured memory usage(set in .curodeconfig).


We will be using Google Cloud Services for this example.  I will be using the LATEST version of Ubuntu with an amd64 architecture for the VM.

## Setting up Firewall
Before creation of any VMs for CursusDB let's create a firewall rule for CursusDB clusters and nodes with a tag of "cursusdb".

![Screenshot from 2023-12-08 15-28-35](https://github.com/cursusdb/cursusdb/assets/102377168/1144ba7f-d895-449e-a240-31d3b7bf6e65)

Click on create _firewall rule_.

Now let's start creating the firewall rule. 

![Screenshot from 2023-12-08 15-30-57](https://github.com/cursusdb/cursusdb/assets/102377168/a32dbf85-c26e-49c7-818c-7f5fd581e3fc)

I like to use a priority of 10 and this rule will be of **ingress** type.

![Screenshot from 2023-12-08 15-32-13](https://github.com/cursusdb/cursusdb/assets/102377168/6690be69-6885-4d69-81d6-b8ef99ff8008)

For ports the defaults on CursusDB are:
**Cluster:** 7681

**Node:** 7682

So we will specify under TCP 7681 and 7682.

![Screenshot from 2023-12-08 15-33-33](https://github.com/cursusdb/cursusdb/assets/102377168/a571886d-f9d7-4667-a0eb-c2c45e3ed307)

Then create the rule.

## Setting up Firewall
If you want to create static ip addresses now you can do so or follow how I do it during VM creation.

## Creating VM
We will create a vm named cursusdb-cluster-0
![Screenshot from 2023-12-08 15-23-41](https://github.com/cursusdb/cursusdb/assets/102377168/5f1f30f6-3a61-43f1-9772-1bef4ba6a021)

For machine type use whatever you please for your cluster. As stated I am going to use Ubuntu 23.04.
![Screenshot from 2023-12-08 15-25-35](https://github.com/cursusdb/cursusdb/assets/102377168/e98d238e-30cc-43b4-a8fb-520a96f48969)

_Make sure to use amd64 as that's was going to be used in this wiki._

Under advanced network options put in "cursusdb" the firewall rule tag you created.
![Screenshot from 2023-12-08 15-35-58](https://github.com/cursusdb/cursusdb/assets/102377168/237c5a31-62c5-4650-917e-30f333a2b9fe)

Now let's also reserve an external static ip address for the CursusDB cluster we are creating.  We will name it **_cursusdb-cluster-0-external-static-ip_**.

![Screenshot from 2023-12-08 15-37-12](https://github.com/cursusdb/cursusdb/assets/102377168/447724de-eab3-4a4d-a6b1-d2fe3654a7b5)

Now you're all set, hit create and now let's move onto setting up the VM!.

## Configuring VM
Once you have created your VM.  SSH into it.  I'm gonna SSH into the VM using Google's Cloud Shell.

First thing I'm gonna do is run:
`sudo apt-get update`

![Screenshot from 2023-12-08 15-46-16](https://github.com/cursusdb/cursusdb/assets/102377168/663d0d10-5289-4abd-8465-74025d46ca18)

Then we will download the latest version of the CursusDB cluster and node binaries for linux amd64.
![Screenshot from 2023-12-08 15-47-07](https://github.com/cursusdb/cursusdb/assets/102377168/cb8e3808-a942-4cee-a5fa-3be1caf2426e)

**Cluster**
https://downloads.cursusdb.com/cursus/v1.5.2/linux/amd64/cursus-v1.5.2-amd64.tar.gz

**Node**
https://downloads.cursusdb.com/curode/v1.5.2/linux/amd64/curode-v1.5.2-amd64.tar.gz

We will wget to download the tars onto the vm.
```
wget https://downloads.cursusdb.com/cursus/v1.5.2/linux/amd64/cursus-v1.5.2-amd64.tar.gz
```

```
wget https://downloads.cursusdb.com/curode/v1.5.2/linux/amd64/curode-v1.5.2-amd64.tar.gz
```

![Screenshot from 2023-12-08 15-49-30](https://github.com/cursusdb/cursusdb/assets/102377168/0ee9b9cd-0fc8-4f94-9c2c-5197e2a9a4b1)

Now we will extrat both tars.

```tar -xzvf cursus-v1.5.2-amd64.tar.gz && tar -xzvf curode-v1.5.2-amd64.tar.gz```

Now we will start up cursus first which is the CursusDB Cluster to configure a shared key, an initial user and a **.cursusconfig** yaml.

```./cursus```

![Screenshot from 2023-12-08 15-52-15](https://github.com/cursusdb/cursusdb/assets/102377168/578ef282-8ce9-4ace-a6c2-b51423db1d05)

After entering a username, password and shared key you will now have a .cursusconfig file.

![Screenshot from 2023-12-08 15-52-36](https://github.com/cursusdb/cursusdb/assets/102377168/00d52f42-defc-47bc-8713-4a32c3e229b8)

The cluster is telling you to setup at least 1 node.  We will add an internal node in-which we will start shortly.

Let's add the node into the cursusconfig yaml file using nano

```nano .cursusconfig```

**Before**
```
  GNU nano 7.2                                     .cursusconfig                                               
nodes: []
host: 0.0.0.0
tls-node: false
tls-cert: ""
tls-key: ""
tls: false
port: 7681
key: QyjlGfs+AMjvqJd/ovUUA1mBZ3yEq72y8xBQw94a96k=
users:
    - Y3Vyc3VzZGI=:eHkFDKbZhMB/kHgZSOgM4s/q6AArn/H5o2x3w3gNk20=
node-reader-size: 10240
```

**After**
```
  GNU nano 7.2                                     .cursusconfig                                               
nodes:
    - host: 0.0.0.0
      port: 7682
      replicas: []
host: 0.0.0.0
tls-node: false
tls-cert: ""
tls-key: ""
tls: false
port: 7681
key: QyjlGfs+AMjvqJd/ovUUA1mBZ3yEq72y8xBQw94a96k=
users:
    - Y3Vyc3VzZGI=:eHkFDKbZhMB/kHgZSOgM4s/q6AArn/H5o2x3w3gNk20=
node-reader-size: 10240
```

**When using CursusDB in production make sure to use TLS!**
https://cursusdb.com/documentation#tls-with-certbot

Above is how you'd use Certbot.

**tls-node** means that the cluster is going to connect to a node that listens to TLS.  This can be configured in the .curodeconfig yaml when setting up a node.



As you can see we add 
```
nodes:
    - 0.0.0.0:7682
```


Which is telling the cluster to use 1 node which is internal.

Let's save that and start up our CursusDB node.

If we tried to start up the cluster without any available nodes we would see this with the node internal node:
![Screenshot from 2023-12-08 15-57-37](https://github.com/cursusdb/cursusdb/assets/102377168/2447491a-4a67-438b-bf2f-b83049738d3f)


Alright set's start Curode a CursusDB cluster node.
```
./curode
``` 

![Screenshot from 2023-12-08 15-58-17](https://github.com/cursusdb/cursusdb/assets/102377168/547663eb-29e1-4cf7-9e18-983d9e09c6e8)

So the node is asking you to set a shared key that you have just set previously on your cluster.  They need to be the same.  This key is also used to keep your data encrypted at rest!

![Screenshot from 2023-12-08 15-59-54](https://github.com/cursusdb/cursusdb/assets/102377168/b6fcb2a3-4534-449e-8f47-f56bc45a145a)

As you can see there was no previous data so a new data file will be created at rest.  Let's shutdown the node and start it again to run in the background using a service.

create a **curode.service** file
```
 sudo nano /etc/systemd/system/curode.service
```

```
[Unit]
Description=CursusDB Cluster Node Service

[Service]
WorkingDirectory=/opt/cursusdb
ExecStart=/opt/cursusdb/curode

Restart=always
RestartSec=3

[Install]
WantedBy=multi-user.target
```

Move curode and cursus into /opt/ directory
```
sudo mkdir /opt/cursusdb
sudo mv curode /opt/cursusdb
sudo mv curode.log /opt/cursusdb
sudo mv .curodeconfig /opt/cursusdb

sudo mv cursus /opt/cursusdb
sudo mv cursus.log /opt/cursusdb
sudo mv .cursusconfig /opt/cursusdb
```


Reload systemctl daemon
``` 
sudo systemctl daemon-reload
```

Start the service and enable to run in background and on restart.

Start your service
```
sudo systemctl start curode.service
```

To check the status of your service
```
sudo systemctl status curode.service
```

To enable your service on every reboot
```
sudo systemctl enable curode.service
```

To disable your service on every reboot
```
sudo systemctl disable curode.service
```

![Screenshot from 2023-12-08 16-01-06](https://github.com/cursusdb/cursusdb/assets/102377168/99270fd4-d18f-45a8-8ecf-6fe553f66617)

As you can see now the node is running in the background and has read previous data into memory!

Now let's start our CursusDB cluster again.

```
./cursus
```

![Screenshot from 2023-12-08 16-01-54](https://github.com/cursusdb/cursusdb/assets/102377168/52805f20-1265-4db7-a2c9-4330bc942c6b)


You are all set with database setup!  Now we can access the CursusDB cluster and start querying it by the external static ip we setup prior.

## Accessing and querying database
Let's download **curush** the CursusDB shell program to communicate with our cluster.  This is one of the many ways we can communicate with our Cluster.
![Screenshot from 2023-12-08 16-03-33](https://github.com/cursusdb/cursusdb/assets/102377168/7ea4af7e-b1d5-42de-86d0-434810f65dd4)


https://cursusdb.com/downloads#:~:text=Curush%20%2D%20CursusDB%20Cluster%20Shell

There are multiple OS options.  I'm using Ubuntu at home so here is an example of me querying the database.
![Screenshot from 2023-12-08 16-13-05](https://github.com/cursusdb/cursusdb/assets/102377168/8f9830d9-660f-4d98-ba66-5869744340f2)


You'll get prompted for a username and password to login as a database user.  You have all permissions as the first initial user.  Simply Read and write.

![Screenshot from 2023-12-08 16-14-23](https://github.com/cursusdb/cursusdb/assets/102377168/578d5d49-8937-4296-b0aa-423023a57065)


You can also enter invalid credentials as seen above.

Once you enter right credentials, there you are you are now using the CursusDB Shell!
![Screenshot from 2023-12-08 16-15-23](https://github.com/cursusdb/cursusdb/assets/102377168/0fb4c142-b7bb-4e13-b6e1-d620280b29e2)


## Inserting documents
Let's insert a record into a collection that does not exist yet.  Inserting into a non-existent collection will create it.

``` 
insert into users({"firstName": "Alex", "lastName": "Padula", "age": 28, "email!": "me@alexpadula.com"});
```

Every query MUST end with a semi colon.

As you can see I am inserting a json document.  You might also notice one of the keys contains an exclamation mark.  **"email!"**  what I'm stating there is hey if an email with "me@alexpadula" already exists don't create another one.  You can choose to use 'string literal' OR use double quotes "string literal".

Now the cluster is gonna give you back a json response.
```
{"insert":{"$id":"f7faf075-4a29-497d-b56a-a89a2767ec32","age":28,"email":"me@alexpadula.com","firstName":"Alex","lastName":"Padula"},"message":"Document inserted","statusCode":2000}
```

You'll see the document is now inserted with also a unique "$id".  This is a unique id across every node.

Let's try to insert the exact same query.  Now mind you, we used an exclamation mark on the **email** key so the value cannot be inserted again within the user collection.
![Screenshot from 2023-12-08 16-21-40](https://github.com/cursusdb/cursusdb/assets/102377168/e6ad614c-1aaf-4124-8d9c-3bfd347a9ab7)

Ouu, a **document exists 4004**.  Well, a document exists with a key and value of "email" and "me@alexpadula.com".

## Selecting documents

Now that we have inserted 1 document, let's select ALL of them using the * and select action.   Very similar to SQL.
We will select all from the users collection across every node.

```
select * from users; 
```

Mind you the semicolon.
![Screenshot from 2023-12-08 16-23-49](https://github.com/cursusdb/cursusdb/assets/102377168/350697a3-e166-4ef1-a646-55c83494b205)

Great so as you can see our internal node has 1 document within a user collection.

There are many ways to query for data with CursusDB.

For example in regards to the select action:

We can select all from a collection:
```
select * from users;
```

### Slicing and Paginated Selects
We can slice up the select.
``` 
select 0,1 from users;
```

``` 
select 2,3 from users;
```

This would be used for pagination let's say.

### Limiting
select 1 from users where name == 'Alex' || name == 'John';

### Combinations of conditionals 
Conditionals
* &&
* ||

select * from users where name == 'Alex' && age == 28;
select * from users where name == 'Alex' || age == 28;
select * from users where tags == "tag1";
select * from users where name == 'Alex' && age == 28 && tags == 'tag1';


## Operators
* >
* >=
* <
* >=
* ==
* !=
## Conditionals
* &&
* ||
## Actions
* select
* update
* delete


## Updating documents

Examples
```
update 1 in users where age >= 28 set name = 'Josie';
update * in users where age > 24 && name == 'Alex' set name = 'Josie', age = 52;
...
```


## Deleting documents
```
delete * from users where age >= 28 || age < 32;
delete 0,5 from users where age > 28 && name == 'Alex';
...
```

What goes for selects mainly go for the other actions as well in regards to operators and conditionals.


I hope you enjoy CursusDB !




