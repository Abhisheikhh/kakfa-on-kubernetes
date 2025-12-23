# Kafka on Kubernetes (Single Broker – KRaft)

This repository contains a working Apache Kafka setup on Kubernetes using **KRaft mode** (no ZooKeeper).

## Features
- Single-broker Kafka (Apache image)
- KRaft mode enabled
- Persistent storage using PVC
- Headless service for stable DNS
- Separate Kafka tools pod for producer/consumer testing
- Fixed consumer timeout issue caused by internal topic replication

## Key Fix (Important)
For single-broker Kafka, the following configs are mandatory:
- offsets topic replication factor = 1
- transaction state log replication factor = 1

Without this, consumers will timeout even though Kafka appears healthy.

## How to Deploy

```bash
kubectl apply -f kafka-headless.yaml
kubectl apply -f kafka-statefulset.yaml
kubectl apply -f kafka-tools.yaml

## Kafka UI (Web Dashboard)

This project includes Kafka UI for visual monitoring of:
- Topics
- Messages
- Consumer Groups
- Offsets and Lag

### Deploy Kafka UI
```bash
kubectl apply -f kafka-ui/kafka-ui-deployment.yaml
kubectl apply -f kafka-ui/kafka-ui-service.yaml

http://localhost:30080
