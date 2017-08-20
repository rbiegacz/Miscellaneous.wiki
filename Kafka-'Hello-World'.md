Here is a pair of simple Python scripts that you can use as a 'Hello World' for your installation of Kafka server.

kafka_client is a script that reads from a specific topic from Kafka server.
* run it in the following way: python kafka_client.py to use default values
* you can specify the name of the topic, IP address and port of Kafka server (run python kafka_client.py -h for CLI options)

kafka_producer is a script that produces messages within a given topic on Kafka server.
* run it in the following way: python kafka_producer.py to use default values
* you can specify the name of the topic, IP address and port of Kafka server (run python kafka_producer.py -h for CLI options)
