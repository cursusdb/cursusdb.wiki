# **OLD REFER TO CURSUSDB DOCS - https://cursusdb.com/documentation**

In this wiki you will learn how to take what we did on the initial setup here:
https://github.com/cursusdb/cursusdb/wiki/Hosting-CursusDB-on-a-single-VM

and make a production ready REST api with Node.JS!

## Securing cluster
We must make the transmission secure and convert the raw TCP connection to a TLS one which will be encrypted.  To do this the cluster must use a TLS listener as opposed to a TCP one.  With that this is all configured within your **.cursusconfig** yaml file.  

I like to use Certbot for this step but mind you, you will need an FQDN;  Say something like cdb-cluster0.example.com.  This will tie to your static ip address you setup previously.

### Setting up DNS
Go to your DNS provider, select a domain and for A-NAME do something fancy like "cdb-cluster0" pointing to your CursusDB cluster.
![Screenshot from 2023-12-08 16-47-58](https://github.com/cursusdb/cursusdb/assets/102377168/4ee0d6c8-33cc-47a9-8e0c-ad0b8fb7e215)

### Configure Certbot and Cluster
Let's SSH into the VM we created previously in the "Hosting-CursusDB-on-a-single-VM" wiki.
We will setup TLS for our cluster.

_**Again this is a Ubuntu 23.04 example.**_

If you have any Certbot packages installed using an OS package manager like apt, ect, you should remove them before installing the Certbot snap. This ensures that when you run the command certbot the snap is used rather than the installation from your OS package manager.
```
sudo apt-get remove certbot
```
OR
```
sudo dnf remove certbot
```
OR
```
sudo yum remove certbot
```

Then install certbox
```
sudo snap install --classic certbot
```

Run the following in your command line to ensure that the certbot command can be run.
```
sudo ln -s /snap/bin/certbot /usr/bin/certbot
```


_**Note: Certbot requires ports 80 and 443**_
![Screenshot from 2023-12-08 16-58-21](https://github.com/cursusdb/cursusdb/assets/102377168/564eab7c-eb87-48e8-ba10-885cc099158a)


Setup cert for FQDN example cdb-cluster0.example.com

```
sudo certbot certonly --standalone -d cdb-cluster0.example.com
```

```
Saving debug log to /var/log/letsencrypt/letsencrypt.log
Requesting a certificate for cdb-cluster0.example.com

Successfully received certificate.
Certificate is saved at: /etc/letsencrypt/live/cdb-cluster0.example.com/fullchain.pem
Key is saved at:         /etc/letsencrypt/live/cdb-cluster0.example.com/privkey.pem
This certificate expires on 2024-02-24.
These files will be updated when the certificate renews.
Certbot has set up a scheduled task to automatically renew this certificate in the background.

- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
If you like Certbot, please consider supporting our work by:
* Donating to ISRG / Let's Encrypt:   https://letsencrypt.org/donate
* Donating to EFF:                    https://eff.org/donate-le
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
Now with your cert and key ready you can setup your .cursusconfig and or .curodeconfig
```

Now with our cert created we can configure our cluster to use it.  use ``nano`` or whatever you want to modify .cursusconfig.

```
nano .cursusconfig
```

**BEFORE**
```
nodes:
    - 0.0.0.0:7682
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

**AFTER**
```
nodes:
    - host: 0.0.0.0
      port: 7682
      replicas: []
host: 0.0.0.0
tls-node: false
tls-cert: "/etc/letsencrypt/live/cdb-cluster0.example.com/fullchain.pem"
tls-key: "/etc/letsencrypt/live/cdb-cluster0.example.com/privkey.pem"
tls: true
port: 7681
key: QyjlGfs+AMjvqJd/ovUUA1mBZ3yEq72y8xBQw94a96k=
users:
    - Y3Vyc3VzZGI=:eHkFDKbZhMB/kHgZSOgM4s/q6AArn/H5o2x3w3gNk20=
node-reader-size: 10240
```

Now your cluster will run securely.


I will be using Google's Cloud Run for this example. This will require a GCS account.  Once you have one you can continue.


## Creating Node.JS application
Let's create a folder for our application and cd into it.

``` 
mkdir cursusdb-rest-api-example
cd cursusdb-rest-api-example
``` 

Now let's initialize gcloud CLI as this is what we will be using to deploy our REST API service.
``` 
gcloud init
```

```
gcloud config set project YOUR_PROJ_ID
```

Again I am using Ubuntu on my home work system.

Now let's create a **package.json**
```
{
  "name": "cursusdb-rest-api-example",
  "description": "Simple REST api example using CursusDB as a database.",
  "version": "1.0.0",
  "private": true,
  "main": "index.js",
  "scripts": {
    "start": "node index.js"
  },
  "engines": {
    "node": ">=16.0.0"
  },
  "author": "YOUR NAME OR ORG HERE",
  "license": "unlicensed",
  "type": "module",
  "dependencies": {
    "express": "^4.17.1",
    "cursusdb-node": "^0.0.4"
  }
}
```

**index.js**
```
import express from 'express'
import cluster from 'cursusdb-node'

const app = express();

app.use(express.json());

// Get all posts
app.get('/posts', async (req, res) => {
    const results = await cluster.query("select * from posts;")
    res.send(results)
});

// Insert new post into posts collection
app.post('/posts', async (req, res) => {
    // posts collection json document structure example:
    // {"title": "Test post 1", "body": "Hello world!"}
    const results = await cluster.query(`insert into posts(${JSON.stringify(req.body)});`)
    res.send(results)
});

// Takes a post title and updates body
app.put('/posts', async (req, res) => {
    const results = await cluster.query(`update 1 in posts where title == '${req.body.title}' set body = '${req.body.body}';`)
    res.send(results)
    
});

// Takes a post title and deletes it
app.delete('/posts', async (req, res) => {
    const results = await cluster.query(`delete 1 from posts where title == '${req.body.title}';`)
    res.send(results)
});

// On end close database connection
process.on('SIGTERM', () => {
    cluster.close()
});

cluster.connect("cdb-cluster0.example.com", "7681", "cursusdb", "password", true).then(async (c) => {
    console.log("Connected to database cluster.")

}).catch((err) => {
    console.log(err)
})

const port = parseInt(process.env.PORT) || 8080;
app.listen(port, () => {
  console.log(`listening on port ${port}`);
});

```

If you want to join all results from nodes you can do something like below say for selecting all posts.  Mind you the cluster is limited a response buffer so you can't just select 1 million documents.  PAGINATE.

```
    const results = await cluster.query("select * from posts;")

    let joined = []

    JSON.parse(results).forEach((n) => {
        joined = joined.concat(n[Object.keys(n)[0]])
    })
```

Now you can restrict access to your cluster but I've made it so I can access it with any IP address.

With that I am able to test locally with Postman.  

To do that you must install everything within **package.json**
```
npm install 
```
make sure to run within project directory.

Then you simply run
```
node index.js
```
![Screenshot from 2023-12-08 17-47-57](https://github.com/cursusdb/cursusdb/assets/102377168/35aa997d-d367-4e91-affd-43ec089b2ebb)


**Dockerfile**
```
FROM node:18-slim
WORKDIR /usr/src/app
COPY package*.json ./
RUN npm install --only=production
COPY . ./
CMD [ "node", "index.js" ]
```

Now within your directory simply run:
```
gcloud run deploy
```

Configure the name of your service, region, so forth.  Your API is deployed and ready to go.


**Project Files:** https://downloads.cursusdb.com/cursusdb-nodejs-rest-api-example.zip
