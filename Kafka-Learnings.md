Kafka

Topics     -

Partitions

Offsets

Order

TTL

Immutable

Kafka Cluster

Brokers(integer)


https://cloudbugs.sridhru.com/
Fault Tolerance/Persistance

Topic Replication Factor - > 1, each partiition in a topic is replicated twice if RF = 2

Only one broker can be a leader of a partition.

--------------

Producers - write to topics

acks ,0,1,all

key- same partition (to maintain order on that key)

--------------

Consumers - read to topics

Consumer Groups

more consumers than partitions, consumers will be inactive

Consumer offsets - are committed to kafka topic named - __consumer_offsets

consumers commit  offsets - before processing - at most once, after processing - at leastonce, exactly once.

Kafka Broker Discovery

zookeeper - without this kafka cant work

zookeper, (3,5,7) - one leader(writes) and followers(reads)





kafka_2.12-2.3.0>zookeeper-server-start.bat config/zookeeper.properties



kafka_2.12-2.3.0>kafka-server-start.bat config/server.properties



kafka_2.12-2.3.0>kafka-topics.bat --zookeeper 127.0.0.1 --create --topic first_topic --partitions 2 --replication-factor 1



kafka_2.12-2.3.0>kafka-topics.bat --zookeeper 127.0.0.1:2181 --list



kafka_2.12-2.3.0>kafka-topics.bat --zookeeper 127.0.0.1:2181 --topic first_topic --describe



kafka_2.12-2.3.0>kafka-topics.bat --zookeeper 127.0.0.1:2181 --create -topic second_topic --partitions 6 --replication-factor 1

WARNING: Due to limitations in metric names, topics with a period ('.') or underscore ('_') could collide. To avoid issues it is best to use either, but not both.

Created topic second_topic.



kafka_2.12-2.3.0>kafka-topics.bat --zookeeper 127.0.0.1:2181 --list

first_topic

second_topic



kafka_2.12-2.3.0>kafka-topics.bat --zookeeper 127.0.0.1:2181 --topic second_topic --describe

Topic:second_topic      PartitionCount:6        ReplicationFactor:1     Configs:

        Topic: second_topic     Partition: 0    Leader: 0       Replicas: 0     Isr: 0

        Topic: second_topic     Partition: 1    Leader: 0       Replicas: 0     Isr: 0

        Topic: second_topic     Partition: 2    Leader: 0       Replicas: 0     Isr: 0

        Topic: second_topic     Partition: 3    Leader: 0       Replicas: 0     Isr: 0

        Topic: second_topic     Partition: 4    Leader: 0       Replicas: 0     Isr: 0

        Topic: second_topic     Partition: 5    Leader: 0       Replicas: 0     Isr: 0



kafka_2.12-2.3.0>kafka-topics.bat --zookeeper 127.0.0.1:2181 --topic second_topic --delete

Topic second_topic is marked for deletion.

Note: This will have no impact if delete.topic.enable is not set to true.