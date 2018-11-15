## Load Balancing & Throughput
Load Balancing is tested using JMeter the following are the steps to conduct the test
* Install JMeter 
* Add get requests for each of the services
* Select the number of requests to be sent for each of these services
* Run the service
### Jersey Services Test

* 10,000 requests were sent to the getBooks service written in Java Jersey. It was able to successfully process all requests with a throughput of 1788 requests per second. Although it failed when 100,000 requests were sent indicating that it stills needs improvement.

All requests were successfully processed taking about 15-20ms for each request -  
![](https://github.com/airavata-courses/NetBoox/blob/master/testing_results/jersey_test1.png)  
  
Got correct response -  
![](https://github.com/airavata-courses/NetBoox/blob/master/testing_results/jersey_test2.png)  
  
Throughput was found to be 1788 requests per second with 0% errors -  
![](https://github.com/airavata-courses/NetBoox/blob/master/testing_results/jersey_test3.png)  
  
### Nodejs Services Test

1,000 requests were sent to the getUserProfile service written in Nodejs. It was able to successfully process all requests with a throughput of 228 requests per second. Although it failed when 10,000 requests were sent indicating that it stills needs improvement.

Got correct response -  
![](https://github.com/airavata-courses/NetBoox/blob/master/testing_results/nodejs_test1.png)

All requests were successfully processed -  
![](https://github.com/airavata-courses/NetBoox/blob/master/testing_results/nodejs_test2.png)

Throughput was found to be 228 requests per second with 0% errors -  
![](https://github.com/airavata-courses/NetBoox/blob/master/testing_results/nodejs_test3.png)

## Fault Tolerant

Chaos Butler inspired from chaos monkey is developed for Jenkins injects random chaos in Jenkins build-agents which has a direct effect on the microservices. The Chaos Butler also logs its actions to the main log. The below are the steps we followed to configure chaos-butler and the resulting logs.

![](https://github.com/airavata-courses/NetBoox/blob/master/testing_results/chaos_butler1.png)

![](https://github.com/airavata-courses/NetBoox/blob/master/testing_results/chaos_butler2.png)

![](https://github.com/airavata-courses/NetBoox/blob/master/testing_results/nodejs_chaos.png)
 
We also attempted to use Trogdor a fault injecting tool for Kafka. But with the current version of Kafka installed on the server, tests didn't execute as expected. For now, below are the steps followed and the last error. 

``` ./bin/trogdor.sh agent --agent.config ./config/trogdor.conf --node-name node0 ```

``` ./bin/trogdor.sh coordinator --coordinator.config ./config/trogdor.conf --node-name node0 ```

![](https://github.com/airavata-courses/NetBoox/blob/master/testing_results/Last%20Error.PNG)

## High Availability

We were able to successfully test High Availability by creating two replicas for one microservice and zoo-keeper directs the traffic to the available service replica. Therefore, if one replica is down the other service gracefully takes care of the requests. 

### Zookeeper Structure and Load Balancing
Load balancing is being taken care of by Zookeeper. Here are the steps that are followed - 
* When the service is first deployed by Jenkins, it registers itself on the Zookeeper.
* It registers the service on an ephemeral node, so the zookeeper node automatically gets deleted as soon as the service stops running on the server.
* Service registers itself on the same path as the path of the service. So, for example the path for getBooks service in Jersey is `/Netbux_Microservice/netbux/books/getBooks`. It gets registered on the node `/Netbux_Microservice/netbux/books/getBooks`. Here are all the paths for Jersey services -

```
/Netbux_Microservice/netbux/authors/getAuthors  
/Netbux_Microservice/netbux/authors/getAuthorById  
/Netbux_Microservice/netbux/books/getBooks  
/Netbux_Microservice/netbux/books/getBookById
```  
* Each replica has its own UUID. In our case, we have two replicas with ids - `22950dc6-fbd0-477d-93e4-104cd2d3d5f8` and `e22ea067-ee48-4249-86b3-c93ad8fab365`

![Zookeeper nodes](https://github.com/airavata-courses/NetBoox/blob/master/testing_results/zookeeper_nodes.png)

* The detailed view of a zookeeper's node can be seen in the image. It contains all information relevant to the service including IP address, port number, service version number, description, registration time etc.  

![Zookeeper node details](https://github.com/airavata-courses/NetBoox/blob/master/testing_results/zookeeper_node_details.png)

* Service discovery is done on front-end. Front-end connects to zookeeper and gets the ip address of the services that are up.

* Load balancing is taken care of by Zookeeper. In our case we have two replicas of same services, so zookeeper distributes the load among them the available service hosts.
