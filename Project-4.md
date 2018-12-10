## Project Overview

Netboox is a platform where users can login/sign up to view and read books. The platform keeps track of user profile and their subscription. We have 5 main categories of microservices written in different languages to handle each of the features such as User profile, Manage Subscription, View Books and Frontend Service. Apart from that, there is Email Service, which sends an email to the user when the subscription starts and ends.

Technologies Used: Node JS, Java Jersey, Python Flask, VueJS, MongoDB, GraphQL, Kafka, ZooKeeper, Jenkins,  Docker, Kubernetes.  
 
## Jetstream Architecture 

![](https://github.com/airavata-courses/NetBoox/blob/master/final%20jetstream%20architecture.png)

## Kubernetes Architecture  

![](https://github.com/airavata-courses/NetBoox/blob/master/Kubernetes%20architecture.png)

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

## Implementation  

### Load Balancing

### Messaging
Kafka is an integral messaging tool used in our system. And we implemented Kafka-clients in python and NodeJS to work with our respective services. Kafka is dependent on Zookeeper which is also used for service discovery.  

### High Availability

With multi-cloud deployment of kubernetes cluseter on JetStream and TACC, the system is highly available. Because even if one of the cloud service provider is down the Zookeeper routes the user request to another Cloud which has appropriate service to handle the request, which makes NetBoox platform is very much accessible.

### Scaling
One of the major advantage of Kubernetes is to easily scale pods by assigning required count to replicas in deployment yaml file or from command line. We choose to specify 3 replicas of each microservice pod in yaml file prior to jenkins build, so that we have consistency in both Kubernetes clusters. Moreover, the kubernetes deployment will ensure that the replica count is always satisfied, for instance if one the pods fails then another pod is started immediately.

## Testing

### Performance before Kubernetes  

When 1000 requests were sent per second to our NodeJs service, we got a throughput of 45 requests per second with nearly 5% errors.   

![](https://github.com/airavata-courses/NetBoox/blob/master/testing_results/nodejs-perf-before-kafka.png)

### Performance after Kubernetes  

When 1000 requests were sent per second to our NodeJs service, we got a throughput of 107 requests per second with 0 errors. By using Kubernetes, our throughput increased by more than double with no errors. This is clearly an improvement over our previous deployment where we didn't use Kubernetes.  

![](https://github.com/airavata-courses/NetBoox/blob/master/testing_results/nodejs-perf-after-kafka.png)

## Evolution

### Phase 1
 In phase 1, we brainstormed on project Idea, came up with design architecture and then started to develop 3 microservices,UI. Apart from that, we deployed the services on JetStream servers and Jenkins is set up for CI/CD and  We were successfully able to test each of the microservices from respective postman,GraphQL without any local setup requirement.

### Phase 2
The system is configured to deploy services via JetStream API rather than Atmosphere and integrated Zookeeper for Service 
  Discovery. Also, Kafka has been configured as messaging-broker between some of our microservices. During this phase we even explored RabbitMQ as an optional messaging-tool.

### Phase 3
 We attempted to profile the current system throughput,fault-tolerance and load balancing with use of tools such 
 as Jmeter, Jenkins-Chaos Butler and created two replicas for one of the services to test Zookeeper functionality for high 
 availability and load balance.

### Phase 4
 We updated the entire system architecture with Kubernetes and Docker. Now, each of the microservices is containerized and push to docker hub. Using Kubernetes, the entire system is successfully deployed on IU JetStream and TACC Cloud, achieving multi-cloud architecture. Each of the services are now scalable,highly available and load-balanced.
	
	
 







