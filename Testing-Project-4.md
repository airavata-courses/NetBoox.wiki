## Project Overview

Netboox is a platform for subscribed users to view and read books. We have 4 main microservices to handle each of the features such as User profile, Manage Subscription, View Books and Frontend Service. Apart from that there is Email Service, which sends an email to user when subscription starts and ends.

Technologies Used: Node JS ,Java Jersey / Spring Boot , Python Flask, VueJS, MONGODB, GraphQL, Kafka, ZooKeeper, Jenkins,  Docker, Kubernetes, 
 
## Architecture 

### Microservices
* User profile
 When the user signs up a new user is added to usersdatabase and the details of user such as username,password,name,email,phone, list of books are maintained. This service also validates when an existing user try to login into Netboox. 
* Manage Subscription
This service keeps track of user subscription, when new user is added subscription is made valid and when the user cancels subscription it is recorded as well. This is used to check if user is valid or not at the time of user login.
* Veiw/Get Books:
View Books service retrieves list of books in the database with all the details of book and display when the user logins and the book is loaded when user selects.
* Frontend Service:
The frontend service basically connects the all the other 3 services userprofile,manage subscription and Get Books.
* Email Service:
The Email service send email when a user subscription starts and ends.This communicates directly with Kafka message broker on appropriate topics.

### Message-Broker
Kafka is used to communicate between user profile and manage subscription. So the user profile is the producer when a new user is created, manage subscription is consumer and viceversa when user cancels subscription.  Email Service listens to specific topics in kafka and works accordingly.
 
### Docker and Kubernetes

### Multi-Cloud Deployment

## Implementation  

### Load Balancing:

### Messaging: 
Kafka is the integral messaging tool used in our system. And we implemented kafka-clients in python and nodejs to work with our respective services. Kafka is dependent on Zookeeper which is also used for service discovery.  
### Scaling: 

### Resource management

## Testing
	
## Conclusion
Summarize how your approach to your system evolved over the semester (or as long as you have been working on it).
	
	
 







