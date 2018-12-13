## Project Overview

Netboox is a cloud-based application where users can read books on a subscription basis. The platform keeps track of user profile and their subscription. We have 5 main categories of microservices written in different languages to provide overall functionality of application such as user profile services, manage subscription services, book/author services, and a frontend service. Apart from that, there is an email service, which sends an email to the user when the subscription starts and ends.

Technologies Used: Node JS, Java Jersey, Python Flask, VueJS, MongoDB, GraphQL, Kafka, ZooKeeper, Jenkins,  Docker, Kubernetes.  

## Microservices
* User profile:
When a new user registers, the appropriate details such as username, password, name, email, phone are added to the database by user profile microservice and it also acts as producer for an addUser topic, a consumer for an updateUserProfile topic in Kafka-broker. When an existing user tries to login into Netboox, the user profile service validates the provided credentials to check if the user is valid and has an active subscription.

* Manage Subscription:
This service keeps track of user subscription and it consumes data from an addUser topic in Kafka-broker. So when a new user is added, the subscription is made valid and added to users database. Similarly, when the user cancels subscription it is recorded and produced to an updateUserprofile topic in Kafka-broker. 

* Author Services:
Author services are used to retrieve authors that have a book in the system. Front-end can retrieve all authors or a particular author by its id.

* Book Services:
Books service can be used to get all books in the system or a particular book by its ID. When a get book service is called it needs information of its authors as well, so the book service discovers the author service from the Zookeeper using the Curator framework and calls the get author service to get information of authors of the book.  

* Frontend Service:
The frontend service basically connects all the other microservices user profile, manage subscription and books. A zookeeper Service discovery is integrated to handle the request from frontend to appropriate microservice.

* Email Service:
The Email service sends an email when a user subscription starts and ends. This communicates directly with Kafka message broker on appropriate topics.

## WorkFlow

![](https://github.com/airavata-courses/NetBoox/blob/master/Workflow.png)

## Multi-Cloud Deployment
We have our application replicated on two clouds. We have two Kubernetes clusters - one is deployed on the IU cloud and the other one on the TACC Cloud - which are an exact replica of each other. When a user hits a service from the frontend, the request gets redirected to either a Kubernetes cluster in IU cloud or TACC cloud. We achieved this by keeping the Zookeeper in between. Zookeeper has a registry for services in both IU and TACC cloud, it redirects the request randomly to any one of the Kubernetes clusters. When a request reaches a Kubernetes cluster, it gets handled appropriately by Kubernetes.  
 
### Jetstream Architecture 

![](https://github.com/airavata-courses/NetBoox/blob/master/final%20jetstream%20architecture.png)

## Kubernetes Architecture  

![](https://github.com/airavata-courses/NetBoox/blob/master/Kubernetes%20architecture.png)

## Docker and Kubernetes
Docker is primarily used to containerize our microservices. For each of the microservice, we created a container image using a Dockerfile and pushed them to public docker hub repositories. These are in turn used to create deployment in Kubernetes. Currently, for each Kubernetes cluster(IU and TACC), we have 6 dedicated worker nodes for Python, Flask, Fronted, Kafka-Broker and 2 workers for Java jersey connected to a master Kubernetes node. 

* Deployment:
We created .yaml files for deployment. We labeled our worker nodes and used those labels to deploy our microservices on a dedicated worker node for that microservice(instead of deploying on all nodes). In our deployment(.yaml) files, we select a node on which Kubernetes should deploy, a docker image to be used for the deployment, number of replicas/pods for each microservice, a rolling update strategy, a label for the deployment and container port on which the microservices are listening. 

* Services:
We created services to expose our microservices running on containers inside of a Kubernetes cluster to the public(the internet). We have a Kubernetes service for each microservice, that exposes the port number on the Kubernetes cluster and map the exposed port number to a port in a container. In our service files, we select a deployment(using labels) that should be used to serve any request landing on the exposed port, we defined the exposed port and the target port inside the container to which the request should be redirected.

![](https://github.com/airavata-courses/NetBoox/blob/master/kubernetes_snapshot.png)

* Proxy and load balancing:
Using the nginx-ingress controller, we configured a proxy for our Kubernetes cluster. Any request hitting the proxy is redirected to a Kuberentes service in our cluster, making all services accessible from a single proxy endpoint. It also does the service load balancing based on the request path. If the path is not present, the request gets redirected to a default back-end. Since we don't have a domain name, we couldn't configure it to redirect requests based on domain and sub-domains. 

![](https://github.com/airavata-courses/NetBoox/blob/master/Nginx_controller_status.png) 

## Multi-level Service Discovery
We have multi-level discovery in our application. Firstly, when a microservice is deployed, it gets the public IP address of the host on which it is deployed and makes an entry in the Zookeeper(on an ephemeral node). The entry in Zookeeper contains relevant information about a service like its UUID, name, IP address, port number, service version, registration time, payload etc. Zookeeper contains multiple copies(IU and TACC) of a single service, it randomly selects an available service and returns its information.    
When a request is received by the Kubernetes cluster on an exposed port, the Kubernetes service discovers the available pods that are associated with the service and redirects the request to any one of them.
We used ephemeral nodes in the Zookeeper so when a service goes down on a host, it's entry is automatically removed from the Zookeeper. This guarantees that the Zookeeper only discovers services that are up with a margin of error nearly 0.

#### Zookeeper entry for IU cloud:  

![](https://github.com/airavata-courses/NetBoox/blob/master/zookeeper%20IU%20cloud.png)

#### Zookeeper entry for TACC cloud:  

![](https://github.com/airavata-courses/NetBoox/blob/master/zookeeper%20TACC%20cloud.png)

## CI/CD
We used Jenkins as our CI/CD tool. It is hosted on our build server. We have a different Jenkins job for different microservices, we choose this strategy as we do not want to redeploy a microservice if no changes have been made to it. This also ensures that even if one part of the build fails, it doesn't affect other microservice builds. When a user commits on the GitHub, a webhook is sent on our build server where Jenkins is hosted. Jenkins initiate a build for a microservice on which changes have been made. In our build process -
* It first pulls latest changes from the git repository.
* Builds a docker image based on the new changes.  
(Note that we have a Dockerfile and a .yaml file on our repository, so any changes in them will also be handled by Jenkins.)
* Pushes the docker image on the docker hub with two tags - Jenkins-build-number and latest.
(Note that this way we have a copy of Docker images from all our previous builds and can roll back if needed.)
* After the latest image has been pushed, it remotely invokes the deployment on the Kubernetes cluster.
* In Kubernetes deployment, it pulls the image with the latest tag and create pods and deploy them on the dedicated worker node.
* It then creates a new Kubernetes service in order to expose the deployment to the internet.
* At this point, Jenkins checks if the build was successful and is stable. If yes, it initiates the deployment on the TACC cloud.

## Messaging
Kafka is used for communicating between the user profile and manage subscription services. So the user profile is the producer when a new user is created, manage subscription is a consumer and vice-versa when the user cancels a subscription. Email Service listens to specific topics in Kafka and works accordingly.  
Kafka is an integrated messaging tool used in our system. And we implemented Kafka-clients in python and NodeJS to work with our respective services. Kafka is dependent on Zookeeper which we also used for service discovery. In the current architecture, Kafka and zookeeper are deployed on one server, where zookeeper primarily does service discovery for Kubernetes cluster deployed on two clouds and Kafka serves as common message-broker for all Kubernetes clusters. The reasons we came up with this architecture is to maintain consistency in data produced and consumed by services as wells as extra resources for Kafka-broker might be required if it has to be deployed on Kubernetes, which is now avoided. 

## High Availability
* We have our application replicated on two clouds, which makes sure our application is accessible even if one cloud goes down.  
* We have multiple pods running of each service so that it can handle more requests.
* We used rolling update strategy in our deployments which makes sure there is at least one pod running before terminating a pod. This guarantees zero-downtime. 
* If one pod goes down, Kubernetes starts another pod immediately.  

## Scaling
* Scaling our application is straight-forward. Currently, we chose to have 3 replicas for each microservice on each cloud.
* If a particular service has to be scaled, all we have to do is to change replica count in our .yaml file and commit.
* As mentioned in CI/CD portion, Jenkins will take care of new deployment. It is configured to handle any changes in Dockerfile and deployment files as well.
* Within a few minutes, our application will be scaled without any need to manually touch the Kubernetes cluster.

## Multi-level Load Balancing  
* Firstly as mentioned above, Zookeeper does the load balancing between IU and TACC clouds choosing any one of them randomly.
* When the request hits the Kubernetes cluster, our Kubernetes service does the load balancing between pods. It chooses any one of the available pods randomly to serve the request. 

## Fault Tolerance
* Kubernetes ensures that replica count is always satisfied, if one pod goes down it immediately brings another one up.
* If one cloud goes down due to a cloud provider's fault, the other cloud can still serve requests.
* Jenkins deploy on the TACC cloud only if the deployment on the IU cloud is successful and is stable. So even if for some reason, a bad build breaks the system - we will still have the TACC deployment up. 

## Testing

### Performance before Kubernetes  

When 1000 requests were sent per second to our NodeJs service, we got a throughput of 45 requests per second with nearly 5% errors.   

![](https://github.com/airavata-courses/NetBoox/blob/master/testing_results/nodejs-perf-before-kafka.png)

### Performance after Kubernetes  

When 1000 requests were sent per second to our NodeJs service, we got a throughput of 107 requests per second with 0 errors. By using Kubernetes, our throughput increased by more than double with no errors. This is clearly an improvement over our previous deployment where we didn't use Kubernetes.  

![](https://github.com/airavata-courses/NetBoox/blob/master/testing_results/nodejs-perf-after-kafka.png)

## Challenges
* Setting up the Kubernetes cluster on Jetstream - configuring the master node and joining worker nodes.
* Docker login on ubuntu need credentials in a CredStore, had to spend some time in changing the config.
* After the Kubernetes installation, Kubectl was unable to bring pods up (was a problem with Kubelet).
* Having multiple entry points for a Dockerfile(needed in our use case).
* Faced problems with cloud provider's default LoadBalancer as OpenStack's LoadBalancer is tricky to implement. It would have been much easier in AWS or Google.
* Docker login through a Jenkins job.
* Configuring the nginx-ingress controller. Configuration was done but it's pod still crashes sometimes, It looks like a version mismatch according to Google.
* Coming up with a way to achieve multi-Cloud deployment, its build strategies, maintaining the exact replica, build fail on one cloud shouldn't affect the deployment on the other cloud. 

## Evolution

### Phase 1
#### Achievements
* Designed the Application Architecture.
* Designed the database architecture.
* Developed three microservices in three different languages.
* Configured CI/CD using Jenkins.

In phase 1, we brainstormed on project Idea, came up with design architecture and then started to develop 3 microservices, UI. Each of the microservices has an individual database set up in MongoDB via mlab. The user id in the UserProfile database is maintained in user's manage subscription database. Also, we deployed the services on JetStream servers allocating one server for each microservice. For CI/CD, Jenkins is configured with our git repository such that Jenkins build takes place from time to time based on git commit and deployed on servers. By the end of this phase, we were successfully able to test each of the microservices from the respective postman, GraphQL without any local setup requirement.

### Phase 2
#### Achievements
* Designed the Jetstream API Architecture.
* Configured Jetstream cloud - private network, security groups, keys, floating IPs and created instances.
* Evolved CI/CD to setup prod environment and deploy the application on a bare metal host.
* Implemented Service Registry and Discovery using Zookeeper.
* Implemented message queues using Kafka.

The system is configured to deploy services via JetStream API rather than Atmosphere and integrated Zookeeper for Service 
Discovery. Also, Kafka has been configured as messaging-broker between UserProfile and ManageSubscription Service. Therefore, Kafka-consumer clients are developed in python, nodejs for the respective microservice and a single kafka-producer is written, to which other microservices can send request payload (data,topic), to produce to kafka-broker.  On a side not we used a Single-ZooKeeper for Kafka as well as for Service Discovery. We programmed zookeeper service discovery for each of microservices using repective frameworks. For instance,Curator frameowork is used for Java (Jersey), node-zookeeper client for Nodejs and kazoo client for python service. Thus, when each microservice is started it registers itself in zookeeper in ephemeral mode such that on session expiration all znodes get deleted. Apart from that,in this phase we even explored RabbitMQ as an optional messaging-tool.

### Phase 3
#### Achievements

* Used several tools to test application for various factors involving distributed systems.
* Tested application for - Performance, high availability, fault tolerance, load balancing.
* Motivation to improve application performance on these factors.

In this phase, we explored different tools and techniques to profile distributed systems. Then we attempted to test our current system throughput using Jmeter. For Java jersey service, 10,000 requests were sucessfully processed with a throughput of 1788 requests per second and for Nodejs service 1,000 requests were successfully handled with a throughput of 228 requests per second. But the system failed to respond when requests of say 100,000 were sent which indicates further improvement is required in load balancing. In addition to that, we learnt about chaos-monkey and found a similar plugin in Jenkins known as Chaos-Butler, which has the ability to insert chaos during jenkins build. We tested high-availability by creating two replicas for one microservice and zoo-keeper directs the traffic to the available service replica. Therefore, if one replica is down the other service gracefully takes care of the requests.

### Phase 4
#### Achievements

* Dockerized all microservices.
* Deployed the application on a Kubernetes Cluster.
* Multi-cloud(IU and TACC) deployment.
* High availability.
* Fault Tolerance.
* Load Balancing.
* Proxy.
* Scalability.   

We updated the entire system architecture with Kubernetes and Docker. Now, each of the microservices is containerized and push to docker hub. Using kubernetes, the entire system is highly scalable and load-balanced compared to our previous verison of the system. The test results for throughput and load-balance are provided above. Along with that, we  successfully deployed kubernetes cluster on IU JetStream and TACC Cloud, achieving multi-cloud architecture. With  zookeeper service discovery, we are able to route traffic to one of the kubernetes cluster which in turn makes our Netboox platform highly available even if the an entire cloud is taken down.

## Steps to test our system

Jenkins URL -
http://149.165.170.200:8080/

Commit on jersey_service, 8-microservice-flask, 5-Microservice-in-Node-JS to initiate build for that particular service.

#### Java/Jersey -  

* IU:  

http://149.165.170.107:30003/Netbux_Microservice/netbux/books/getBooks  
http://149.165.170.107:30003/Netbux_Microservice/netbux/books/getBookById/5bce2a0ceb701011b6151a7b  
http://149.165.170.107:30003/Netbux_Microservice/netbux/authors/getAuthors  
http://149.165.170.107:30003/Netbux_Microservice/netbux/authors/getAuthorById/5bce308c26cda927f84754ea  


* TACC:  

http://129.114.104.238:30003/Netbux_Microservice/netbux/books/getBooks  
http://129.114.104.238:30003/Netbux_Microservice/netbux/books/getBookById/5bce2a0ceb701011b6151a7b  
http://129.114.104.238:30003/Netbux_Microservice/netbux/authors/getAuthors  
http://129.114.104.238:30003/Netbux_Microservice/netbux/authors/getAuthorById/5bce308c26cda927f84754ea  

#### NodeJs:

* IU:
http://149.165.170.107:30001/graphql

* TACC:
http://129.114.104.108:30001/graphql

Then execute the below queries seperately.

```
  mutation{
	addUserProfile (firstName: "Abc", lastName: "Xyz", email: "abc@example.com", password: "abc$#@123"
    phone: "+19999999999", subscriptionValid: true, subscriptionEnds: "September 13, 2018") {
    id
    firstName
    lastName
    phone
    email
    subscriptionValid
    subscriptionEnds
    readList
    errorMsg
  }
}
```

```
mutation{
	updateUserProfile (id:"5b9f2b8bea3ba19f64317a1b", firstName: "Pqr", email: "pqr@example.com") {
    id
    firstName
    lastName
    phone
    email
    subscriptionValid
    subscriptionEnds
    readList
    errorMsg
  }
}
```

```
{
  getAllUserProfiles{
    id
    firstName
    phone
    email
  }
}
```

```
{
  getUserProfile (subscriptionValid:true){
    id
    email
  }
}  
```  

#### Python/Flask:

Below URL is for the IU cloud. If you want to hit the TACC cluster change the address to `http://129.114.104.113:30002/` 

* Using Postman: you can run the following POST/GET Requests

    ```
    Type:         POST
    Content-Type: JSON(application/json)
    URL:          http://149.165.170.107:30002/manage_subscription/addUser
    BODY:         {"firstname": "keerthi", "lastname": "naredla", 
               "email" : "knaredla@iu.edu","phone": 8123189999,"subscriptionValid":"True"}
    ```

    ```
    Type:         GET
    URL:          http://149.165.170.107:30002/manage_subscription/findOneUser/knaredla@iu.edu
    ```

    ```
    Type:         GET
    URL:          http://149.165.170.107:30002/manage_subscription/findAllUsers
    ```

    ```
    Type:         DELETE
    URL:          http://149.165.170.107:30002/manage_subscription/deleteUser/knaredla@iu.edu
    ```






