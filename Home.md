### Pre-Requisuites : 
- Kafka Server up and running (locally or remotely) [for local setup u will need to keep zookeeper running as well]
     * download location : [Click  Here](https://www.apache.org/dyn/closer.cgi?path=/kafka/1.0.0/kafka_2.11-1.0.0.tgz)


***

## **STEPS**

* Load the repo in eclipse
* Open Contants.java and set Kafka server host and Port to which it is lisntening
* set the Topic to which you the pub sub to happen. [it should be same as the topic which u created using 
           * kafka-topics.bat --create --zookeeper localhost:2181 --replication-factor 1 --partitions 1 --topic test ]
* Run ProjectRunner.java as java application
* observer the regions health is getting printed every 2.5 seconds on the console.



* Although its a single project but producer and consumer are not communicating with each other.
* They use kafka to publish and subscribe the HTTP Events.
* threshold has been set to high as 0.95 just to see the alert variation. this is needed bcz of randomization in the simulation of 500 and 200 events both events generated almost equally. which will always make the ration in higher decimal values. using higher threshold we avoid this issue and are able to see alerts getting trigger in proper variation.