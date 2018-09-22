
## Quickstart on Docker

For testing you can run it in the [Single Node Basic Deployment on Docker](https://docs.confluent.io/current/installation/docker/docs/installation/single-node-client.html) supplied by confluent. After setting up your Zookeeper, Kafka environment, you can build the Docker image for ethsync locally and run it. Make sure to supply a synced Geth or Parity node.

```
$ sbt docker
$ docker run \ 
    --net=confluent \
    --name=ethsync \
    -e NODES=http://178.128.204.30:8545 \
    -e BROKERS=kafka:9092 \
    -e SCHEMA_REGISTRY=http://schema-registry:8081 \
    -e TOPIC=full-transactions \
    -e FORMAT=full \
    -e NAME=mainnet \
    com.reebo/core
```