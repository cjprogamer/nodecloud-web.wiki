![logo](https://github.com/cloudlibz/nodecloud/blob/master/assets/logo.png)

# Introduction

Let's understand what is NodeCloud and what exactly it does. NodeCloud is a standard library to get single API on the open cloud with multiple providers. Making open cloud easily accessible and managed. 
**nodecloud-web provides an interactive front-end for nodecloud. Making it more user-friendly and more easy to use.** 

# Purpose 

There are multiple cloud service providers such as Amazon Web Services, Google Cloud Platform, and Alibaba Cloud. NodeCloud gives you a simple point of interaction with the above cloud providers and allows you to interact with them by creating services, deleting them, updating them and many more.

# Design

NodeCloud-web's frontend(client-side) is built with react-redux and the backend(server-side) uses node js-express.

## Service Providers

- AliCloud (yet to be implemented)
- Amazon Web Services (AWS)
- Azure
- DigitalOcean (yet to be implemented)
- Google Cloud Platform (GCP)

## Service Types

> - \*yet to be implemented

| Service Category        | Service          | AWS            | GCP                               | Azure                       | DigitalOcean* | AliCloud*
| ----------------------- | ---------------- | -------------- | --------------------------------- | --------------------------- | ----------------------- | ----------------------- |
| Compute                 | IaaS             | EC2            | Compute Engine                    | Virtual Machine             | Droplets | ECS | 
|                         | Containers       | ECS            | -                                 | -                         | - | - |
|                         | Kubernetes\*     | EKS            | Kubernetes Engine                 | AKS                         | DO Kubernetes* | - |
| Storage                 | Object Storage   | S3             | Cloud Storage                     | Blob, Queue, Table, Files\* | Spaces* | Bucket (OSS) & Table Store* |
|                         | Block Storage    | EBS            | Persistent Disks                  | - | Volumes | - |
| Networking              | Load Balancer    | ELB            | GC Load Balancing\*               | Virtual Networks | DO Load Balancers | SLB |
|                         | Peering          | Direct Connect | Direct Peering*, Carrier Peering* | Azure API   | - | - |
|                         | DNS              | Route53        | Google DNS                        | Azure DNS\* | DO DNS* | Alibaba DNS |
| Databases               | RDBMS            | RDS            | Cloud SQL\*                       | Azure Database              | Managed Postgres* | Apsara RDS |
|                         | NoSQL: key-value | DynamoDB       | Cloud Datastore                   | - | - | Apsara for MongoDB |
|                         | NoSQL: indexed   | -              | Cloud Datastore                   | - | - | - |
| Security/ Authorization | IAM              | AWS IAM        | -                                 | -                           | - | - |
| Utilities               | Apps management  | -              | -                                 | WebApps                     | - | - |

You can find the NodeCloud repository and more information on nodecloud by clicking [here.](https://github.com/cloudlibz/nodecloud)

![Screenshots GIF](https://github.com/cloudlibz/nodecloud-web/blob/master/screenshots/screenrecord.gif)

# Installation

## clone or download

```sh
$ git clone https://github.com/cloudlibz/nodecloud-web.git
$ npm i
```

## Project Structure

```
server/
   package.json
   .env (to create .env, check [prepare your secret session])
client/
   package.json
...
```

## Usage (run fullstack app on your machine)

## Client Side (PORT: 8081)

```sh
$ cd client   // go to client folder
$ npm i       // npm install pacakges

// deployment for client app
$ npm start // this will compile the react code using webpack and run them at port 8081 by default
```

## Server Side (PORT: 4000)

## Prepare your secret

You need to add a JWT_SECRET in .env

## Start

```sh
$ cd server   // go to server folder
$ npm i       // npm install pacakges
$ npm run // this will build the server code
```

## Docker

```sh
$ cd nodecloud-web
$ docker-compose up
```

## API Documentation

[API docs](https://app.swaggerhub.com/apis/amrita019/nodecloud-web/1.0.0)

## Screenshots

<p align="center">
  <img src="https://github.com/cjprogamer/nodecloud-web/blob/master/screenshots/Screenshot_Login.png">
</p>
<p align="center">
  <img src="https://github.com/cjprogamer/nodecloud-web/blob/master/screenshots/Screenshot_Dashboard.png">
</p>
<p align="center">
  <img src="https://github.com/cjprogamer/nodecloud-web/blob/master/screenshots/Screenshot_Create.png">
</p>



