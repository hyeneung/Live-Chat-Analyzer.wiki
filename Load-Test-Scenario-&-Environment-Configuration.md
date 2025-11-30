# Load Test Scenario & Environment Configuration

This document outlines the scenario for load testing the real-time chat system and details the configuration of the execution environment.

## 1. Load Test Scenario

### 1.1. Objective

The primary goal of this load test is to evaluate the performance and stability of the chat system under a high-volume messaging load. The test simulates a large number of concurrent users sending messages at a steady rate, allowing us to measure message processing latency, resource utilization, and overall system reliability. This scenario specifically targets the latency improvements made by refactoring the `chat-server` to publish messages directly to Redis.

### 1.2. Test Configuration

The load test is configured using the following parameters from the `load-test/.env` file:

| Parameter                      | Value                                                | Description                                                              |
| ------------------------------ | ---------------------------------------------------- | ------------------------------------------------------------------------ |
| `WEBSOCKET_URL`                | `https://api.live-streaming.store/chat/ws`           | The target WebSocket endpoint for the `chat-server`.                     |
| `NUM_CLIENTS`                  | `500`                                                | The total number of concurrent WebSocket clients to simulate.            |
| `RAMP_UP_TIME_SECONDS`         | `30`                                                 | The duration over which all clients will be gradually connected.         |
| `MESSAGES_PER_SECOND_PER_CLIENT` | `0.5`                                                | The average number of messages each client sends per second.             |

### 1.3. Execution Flow

1.  **Ramp-up Phase (0-30 seconds)**: The test begins by gradually connecting 500 clients over a 30-second period. This equates to approximately 16-17 new client connections per second, preventing a sudden connection spike.
2.  **Steady-State Phase**: Once all clients are connected, they begin sending messages. Each of the 500 clients sends, on average, one message every two seconds.
3.  **Peak Load**: The system reaches a sustained peak load where it is expected to process **250 messages per second** (500 clients * 0.5 messages/sec/client) from the clients, in addition to handling the fan-out delivery back to all 500 clients via Redis Pub/Sub.

## 2. System Execution Environment

The services are deployed on an Azure Kubernetes Service (AKS) cluster with the following node and service configurations.

### 2.1. Kubernetes Node Pools

The cluster consists of two node pools with different VM sizes to accommodate system and user workloads.

| Pool Name     | Instance Type     | vCPUs | Memory | OS    | Description                               |
| ------------- | ----------------- | ----- | ------ | ----- | ----------------------------------------- |
| `agentpool`   | `Standard_D4as_v4`| 4     | 16 GiB | Linux | Primary node pool for system components.  |
| `a`           | `Standard_B2as_v2`| 2     | 8 GiB  | Linux | Secondary node pool for user applications.|

### 2.2. Service Deployment Configuration

The key components of the real-time data pipeline are configured as follows:

| Service               | Replicas / Parallelism                                 | Details                                                                                           |
| --------------------- | ------------------------------------------------------ | ------------------------------------------------------------------------------------------------- |
| **Chat Server**       | 2 Replicas                                             | Handles WebSocket connections and the initial message fan-out.                                    |
| **User Server**       | 1 Replica                                              | Manages user authentication and stream metadata.                                                  |
| **Kafka Cluster**     | 3 Brokers                                              | Provides a fault-tolerant message bus.                                                            |
| &nbsp;&nbsp;↳ Topics | 4 Partitions each                                      | All topics (`raw-chats`, `analysis-result`, etc.) are partitioned for parallel consumption.       |
| **Flink Cluster**     | Parallelism: 4 (2 TaskManagers with 2 slots each)      | Aligns with the Kafka topic partition count for optimal parallel processing of sentiment analysis.  |
| **Redis Cluster**     | 1 Master, 3 Replicas                                   | Manages high-throughput Pub/Sub messaging for real-time fan-out and caching.                      |
| **Spark Cluster**     | 1 Master, 1 Worker                                     | Handles periodic batch summarization jobs.                                                        |
| **Databases**         | Cassandra (1 Replica), MySQL (1 Replica)               | Provide persistent storage for chat logs and relational metadata, respectively.                   |
