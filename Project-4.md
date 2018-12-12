## Project Overview

Netboox is a platform where users can login/sign up to view and read books. The platform keeps track of user profile and their subscription. We have 5 main categories of microservices written in different languages to handle each of the features such as User profile, Manage Subscription, View Books and Frontend Service. Apart from that, there is Email Service, which sends an email to the user when the subscription starts and ends.

Technologies Used: Node JS, Java Jersey, Python Flask, VueJS, MongoDB, GraphQL, Kafka, ZooKeeper, Jenkins,  Docker, Kubernetes.  

 
## Jetstream Architecture 

![](https://github.com/airavata-courses/NetBoox/blob/master/final%20jetstream%20architecture.png)

## Kubernetes Architecture  

![](https://github.com/airavata-courses/NetBoox/blob/master/Kubernetes%20architecture.png)

## WorkFlow

![](https://github.com/airavata-courses/NetBoox/blob/master/Workflow.png)

### Microservices
* User profile:
When a new user registers, the appropriate details such as username, password, name, email, phone are added to database by user profile microservice and it also acts as producer for addUser topic, consumer for updateUserProfile topic in kafka-broker. When an existing user tries to login into Netboox, the user profile service validates the username and password to check if the user is valid as wells as subscription is valid or not. 

* Manage Subscription:
This service keeps track of user subscription and it consumes data from addUser topic in kafka-broker. So when a new user is added, subscription is made valid and added to users database. Similarly, when the user cancels subscription it is recorded and produced to updateUserprofile topic in kafka-broker. 

* Author services:
Author services are used to retrieve authors that have a book in the system. Front-end can retrieve all authors or a particular author by its id.
* View/Get Books:
View Books service retrieves the list of books in the database with all the details of the book and displays when the user logins and the book is loaded when the user selects. A book can be retrieved by book id as well. When a get book service is called it needs information of its authors as well, so the book service discovers the author service from the Zookeeper using the Curator framework and calls the get author service to get information of authors of the book.  
* Frontend Service:
The frontend service basically connects all the other 3 services user profile, manage subscription and Get Books. A zookeeper Service discovery is integrated to handle the request from frontend to appropriate microservice
* Email Service:
The Email service sends email when a user subscription starts and ends. This communicates directly with Kafka message broker on appropriate topics.

### Message-Broker
Kafka is used for communicating between the user profile and manage subscription services. So the user profile is the producer when a new user is created, manage subscription is a consumer and vice-versa when the user cancels a subscription.  Email Service listens to specific topics in Kafka and works accordingly.
 
### Docker and Kubernetes
Docker is primarily used to containerize our microservices. For each of the microservice we created container image through Dockerfile and push to public docker hub. These are in turn used to create deployment pods in kubernetes. Currently, for each kubernetes cluster we have 6 nodes such as Python, Flask, Jersey-2, Java, Fronted, Kafka-Broker and each node is a service which has 3 repilcas of pod with respective microservice container running in it.

### Multi-Cloud Deployment
There are two Kubernetes clusters: one is deployed on IU JetStream and the other on TACC Cloud. The user requests traffic is directed to one of these clusters with help of Zookeeper Service Discovery which is specifically developed to do service discovery for Kubernetes cluster deployed on JetStream and TACC. 

#### Zookeeper entry for IU cloud:  

![](https://github.com/airavata-courses/NetBoox/blob/master/zookeeper%20IU%20cloud.png)

#### Zookeeper entry for TACC cloud:  

![](https://github.com/airavata-courses/NetBoox/blob/master/zookeeper%20TACC%20cloud.png)

## Implementation  

### Messaging
Kafka is an integral messaging tool used in our system. And we implemented Kafka-clients in python and NodeJS to work with our respective services. Kafka is dependent on Zookeeper which we also used for service discovery. In the current architecuture, kafka and zookeeper are deployed on one server, where zookeeper primarily does service discovery for kubernetes cluster deployed on multi-cloud and kafka serves as common mesaage-broker for all kubernetes clusters. The reasons we came up with this architecture is to maintain consistency in data produced and consumed by services as wells as extra resources for kafka-broker might be required if it has to be deployed on kubernetes, which is now avoided. 

### High Availability

With the multi-cloud deployment of Kubernetes cluster on JetStream and TACC, the system is highly available. Because even if one of the cloud service providers is down the Zookeeper routes the user requests to another Cloud which has appropriate service to handle the request, which makes NetBoox platform is very much accessible.

### Scaling
One of the major advantages of Kubernetes is to easily scale pods by assigning required count to replicas in deployment yaml file or from the command line. We choose to specify 3 replicas of each microservice pod in yaml file prior to Jenkins build so that we have consistency in both Kubernetes clusters. Moreover, the Kubernetes deployment will ensure that the replica count is always satisfied, for instance, if one of the pods fails then another pod is started immediately.

### Proxy and Load Balancing  

![](https://github.com/airavata-courses/NetBoox/blob/master/Nginx_controller_status.png)
Load Balancing is achieved in two levels. One is through Zookeeper which isn't just for service discovery for Multi-cloud deployments but also acts as service orchestration tool. The user-requests traffic is load-balanced between two kubernetes clusters (in our case) in round-robin style. In the second level, we attempted to build nginx-ingress load-balancer for kubernetes as the default load balancing feature works for certain cloud providers such as google cloud platform and AWS. Therefore, when a user try to hit the endpoint of any service, the request is sent to one of the kubernetes cluster where it does the service-discovery, forward the request to appropriate node and then with nginx-ingress the available pod is chosen to handle the request

### Fault Tolerance

The Kubernetes deployment will ensure that the replica count is always satisfied, for instance, if one of the pods fails then another pod is started immediately.

## Testing

### Performance before Kubernetes  

When 1000 requests were sent per second to our NodeJs service, we got a throughput of 45 requests per second with nearly 5% errors.   

![](https://github.com/airavata-courses/NetBoox/blob/master/testing_results/nodejs-perf-before-kafka.png)

### Performance after Kubernetes  

When 1000 requests were sent per second to our NodeJs service, we got a throughput of 107 requests per second with 0 errors. By using Kubernetes, our throughput increased by more than double with no errors. This is clearly an improvement over our previous deployment where we didn't use Kubernetes.  

![](https://github.com/airavata-courses/NetBoox/blob/master/testing_results/nodejs-perf-after-kafka.png)

## Evolution

### Phase 1
#### Achievements
* Designed the application Architecture.
* Designed the database architecture.
* Developed three microservices three in different language.
* Configured CI/CD using Jenkins.

In phase 1, we brainstormed on project Idea, came up with design architecture and then started to develop 3 microservices,UI. Each of the microservices have individual database set up in mongoDB via mlab. The user id in UserProfile database is mantained in user's manage subscription database. Also, we deployed the services on JetStream servers allocating one server for each microservice. For CI/CD, Jenkins is configured with our git repository such that jenkins build takes place from time to time based on git commit and deployed on servers. By the end of this phase, we were successfully able to test each of the microservices from respective postman,GraphQL without any local setup requirement.

### Phase 2
#### Achievements
* Designed the Jetstream API Architecture.
* Configured Jetstream cloud - private network, instances, security groups, keys, floating IPs.
* Evolved CI/CD to setup prod environment and deploy application on a bare metal host.
* Implemented Service Registry and Discovery using Zookeeper.
* Implemented message queues using kafka.

The system is configured to deploy services via JetStream API rather than Atmosphere and integrated Zookeeper for Service 
Discovery. Also, Kafka has been configured as messaging-broker between UserProfile and ManageSubscription Service. Therefore, kafka-consumer clients are developed in python, nodejs for the respective microservice and a single kafka-producer is written, to which other microservices can send request payload (data,topic), to produce to kafka-broker.  On a side not we used a Single-ZooKeeper for Kafka as well as for Service Discovery. We programmed zookeeper service discovery for each of microservices using repective frameworks. For instance,Curator frameowork is used for Java (Jersey), node-zookeeper client for Nodejs and kazoo client for python service. Thus, when each microservice is started it registers itself in zookeeper in ephemeral mode such that on session expiration all znodes get deleted. Apart from that,in this phase we even explored RabbitMQ as an optional messaging-tool.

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
* Fault Tolerance:
* Load Balancing.
* Proxy.
* Scalability.   

We updated the entire system architecture with Kubernetes and Docker. Now, each of the microservices is containerized and push to docker hub. Using kubernetes, the entire system is highly scalable and load-balanced compared to our previous verison of the system. The test results for throughput and load-balance are provided above. Along with that, we  successfully deployed kubernetes cluster on IU JetStream and TACC Cloud, achieving multi-cloud architecture. With  zookeeper service discovery, we are able to route traffic to one of the kubernetes cluster which in turn makes our Netboox platform highly available even if the an entire cloud is taken down.
	
	
 







