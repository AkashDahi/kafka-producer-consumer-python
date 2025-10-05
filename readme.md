# 🚀 Kafka Producer–Consumer Demo

A minimal **Kafka demo project** using **Docker (Confluent Kafka)** and **Python**.  
This setup includes:
- 🐳 A single **Kafka broker** running in a Docker container  
- 💾 A **Python producer** that sends JSON messages  
- 🪄 A **Python consumer** that reads and prints messages in real time  

---

## 🧠 Architecture Overview

            +---------------------------+
            |     Docker Container      |
            |---------------------------|
            |  Kafka Broker (1 Node)    |
            +---------------------------+

       ↑                         ↓
+--------------------+     +--------------------+
|   producer.py      |     |   consumer.py      |
| sends JSON msgs →  |     | reads messages ←   |
+--------------------+     +--------------------+

