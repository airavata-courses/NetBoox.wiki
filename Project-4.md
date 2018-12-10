## Project Overview

Netboox is a platform for subscribed users to view and read books. We have 5 main categories of microservices written in different languages to handle each of the features such as User profile, Manage Subscription, View Books and Frontend Service. Apart from that, there is Email Service, which sends an email to the user when the subscription starts and ends.

Technologies Used: Node JS, Java Jersey, Python Flask, VueJS, MongoDB, GraphQL, Kafka, ZooKeeper, Jenkins,  Docker, Kubernetes.  
 
## Jetstream Architecture 

![](https://github.com/airavata-courses/NetBoox/blob/master/final%20jetstream%20architecture.png)

## Kubernetes Architecture  

![](https://github.com/airavata-courses/NetBoox/blob/master/Kubernetes%20architecture.png)

### Microservices
* User profile:
When the user signs up a new user is added to users database and the details of the user such as username, password, name, email, phone, list of books are maintained. This service also validates when an existing user tries to login into Netboox. 
* Manage Subscription:
This service keeps track of user subscription when a new user is added subscription is made valid and when the user cancels subscription it is recorded as well. This is used to check if the user is valid or not at the time of user login.
* Author services:
Author services are used to retrieve authors that have a book in the system. Front-end can retrieve all authors or a particular author by its id.
* View/Get Books:
View Books service retrieves the list of books in the database with all the details of the book and displays when the user logins and the book is loaded when the user selects. A book can be retrieved by book id as well. When a get book service is called it needs information of its authors as well, so the book service discovers the author service from the Zookeeper using the Curator framework and calls the get author service to get information of authors of the book.  
* Frontend Service:
The frontend service basically connects all the other 3 services user profile, manage subscription and Get Books.
* Email Service:
The Email service send email when a user subscription starts and ends. This communicates directly with Kafka message broker on appropriate topics.

### Message-Broker
Kafka is used for communicating between the user profile and manage subscription services. So the user profile is the producer when a new user is created, manage subscription is a consumer and vice-versa when the user cancels a subscription.  Email Service listens to specific topics in Kafka and works accordingly.
 
### Docker and Kubernetes

### Multi-Cloud Deployment

## Implementation  

### Load Balancing:

### Messaging: 
Kafka is an integral messaging tool used in our system. And we implemented Kafka-clients in python and NodeJS to work with our respective services. Kafka is dependent on Zookeeper which is also used for service discovery.  
### Scaling: 

### Resource management

## Testing

### Performance before Kubernetes  

When 1000 requests were sent per second to our NodeJs service, we got a throughput of 45 requests per second with nearly 5% errors.   

![](https://github.com/airavata-courses/NetBoox/blob/master/testing_results/nodejs-perf-before-kafka.png)

### Performance after Kubernetes  

When 1000 requests were sent per second to our NodeJs service, we got a throughput of 107 requests per second with 0 errors. By using Kubernetes, our throughput increased by more than double with no errors. This is clearly an improvement over our previous deployment where we didn't use Kubernetes.  

![](https://github.com/airavata-courses/NetBoox/blob/master/testing_results/nodejs-perf-after-kafka.png)

## Evolution
Summarize how your approach to your system evolved over the semester (or as long as you have been working on it).

### Phase 1
 In phase 1, we brainstormed on project Idea, came up with design architecture and then started to develop 3 microservices and a frontend. Apart from that, we deployed the services on JetStream servers and Jenkins is set up for CI/CD and  We were successfully able to test each of the microservices from respective postman,GraphQL without any local setup requirement.

### Phase 2
The system is configured to deploy services via JetStream API rather than Atmosphere and integrated Zookeeper for Service 
  Discovery. Also, Kafka has been integreated as messaging-broker between some of our microservices. During this phase we even explored RabbitMQ as an optional messaging-tool.

### Phase 3
 We attempted to profile the current system throughput,fault-tolerance and load balancing with use of tools such 
 as Jmeter, Jenkins-Chaos Butler and created two replicas for one of the services to test Zookeeper functionality for high 
 availability and load balance.

### Phase 4
 We updated the entire system architecture with Kubernetes and Docker. Now, each of the microservices is containerized and push to docker hub. Using Kubernetes, the entire system is successfully deployed on IU JetStream and TACC Cloud, achieving multi-cloud architecture. Each of the services are now scalable,highly available and load-balanced.
	
	
 







