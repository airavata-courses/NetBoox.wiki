## Load Balancing & Throughput
Load Balancing is tested using JMeter the following are the steps to conduct the test
* Install JMeter from here
* Add get requests for each of the services
* Select the number of requests to be sent for each of these services
* Run the service
The following are the graphs for 10,00 requests sent for each of the services
 
## Fault Tolerant

Chaos butler inspired from chaos monkey is developed for Jenkins injects random chaos in Jenkins build-agents which has direct effect on the microservices. The Chaos Butler also logs its actions to the main log. The below are the steps we followed to configure chaos-butler and the resulting logs.


 
We also attempted to use Trogdor a fault injecting tool for kafka. But with the current version of Kafka installed on the server some of the tests failed and to have new version need to change a lot in config files. For now, below are the steps followed and the last error. 

``` ./bin/trogdor.sh agent --agent.config ./config/trogdor.conf --node-name node0 ```

``` ./bin/trogdor.sh coordinator --coordinator.config ./config/trogdor.conf --node-name node0 ```

![](https://github.com/airavata-courses/NetBoox/blob/master/testing_results/Last%20Error.PNG)

## High Availability

We were able to successfully test High Availability by creating two replicas for one microservice and zoo-keeper directs the traffic to the available service replica, even if one replica is down the other service gracefully takes care of the requests. 

 
## Elasticity
