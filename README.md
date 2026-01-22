# ⛓️ Ethereum Event-Driven Indexer

A high-throughput, horizontally scalable Ethereum indexing pipeline. This project transforms raw blockchain data into a queryable GraphQL API using an event-driven architecture.

## 🏗️ System Architecture
The system is split into three decoupled microservices to ensure high availability and independent scaling:

1. ### The Producer (Ingestion)

   - Source: Maintains a persistent wss:// connection to a specific Ethereum Archive Node.

   - Role: Subscribes to newHeads. Upon receiving a block, it performs a secondary fetch for full block details   and publishes the payload to Kafka.

   - Resilience: Implements automatic reconnection logic and heartbeat monitoring.

2. ### The Consumer (Processing & Storage)

   - Role: Consumes from the Kafka eth-blocks topic.

   - Finality Guard: Implements a 12-block confirmation buffer. Blocks are held in a "pending" state and only committed to the "Finalized" store once the chain depth clears the reorg threshold.

   - Storage: Uses BadgerDB (LSM-tree based Key-Value store) optimized for high-write sequential throughput. Data is serialized using Protobuf for minimal disk footprint.

3. ### The GraphQL API (Query Layer)

   - Role: Provides a flexible interface for clients to fetch block data.

   - Optimization: Direct mapping between GraphQL queries and BadgerDB prefixed keys, allowing for O(1) or O(logn) lookups.

___
## 🛠️ Tech Stack

Language: Go (Golang) 1.21+ (utilizing go.work)

Message Broker: Apache Kafka

Database:

Schema: GraphQL

Serialization:
___

## 📂 Project Structure (WIP)
```

   ├── gitignore
   ├── go.work
   ├── infra
   │   └── docker-compose.dev.yml
   ├── README.md
   ├── scripts
   ├── services
   │   ├── api
   │   │   ├── go.mod
   │   │   ├── graph
   │   │   └── main.go
   │   ├── consumer
   │   │   ├── go.mod
   │   │   ├── indexer
   │   │   └── main.go
   │   └── producer
   │       ├── go.mod
   │       ├── listener
   │       └── main.go
   └── shared
      └── proto

```

## Getting Started

### Prerequisites

   - Go 1.21 or higher
   - Docker & Docker Compose
   - Access to an Ethereum Archive Node (Local or Provider like Alchemy/Infura)

___

## 🛡️ Data Consistency & Reorgs

Ethereum is probabilistic. To ensure the Indexer provides "Truth," we utilize a sliding window buffer:

- New blocks are stored in a temporary namespace.

- Once a block reaches 12 confirmations, it is moved to the permanent namespace.

- If a reorg is detected via parentHash mismatch, the buffer is purged and resynced from the last known good block.

