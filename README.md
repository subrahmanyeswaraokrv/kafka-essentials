Apache Kafka – Learning & Interview Prep Repository

This repository is a complete knowledge hub for Apache Kafka – covering installation guides, setup steps, administration scripts, interview questions, and documents for developers, DBAs, and architects.

📂 Repository Contents

docs/ – Kafka guides, PDFs, and interview Q&A

install/ – Installation & setup scripts for Kafka and dependencies

scripts/ – Useful admin/DevOps scripts (backup, monitoring, rebalancing, etc.)

examples/ – Producer/Consumer sample code (Java, Python, shell)

interview-prep/ – Kafka Interview Q&A PDFs (80+ questions)

configs/ – Kafka configuration templates (server.properties, producer.properties, consumer.properties)

🚀 Kafka Installation & Setup
1. Prerequisites

Java 8+

Zookeeper (if not using KRaft mode)

Linux/Unix server (recommended)

2. Install Kafka (binary download)
wget https://downloads.apache.org/kafka/3.7.0/kafka_2.13-3.7.0.tgz
tar -xvzf kafka_2.13-3.7.0.tgz
cd kafka_2.13-3.7.0

3. Start Zookeeper & Kafka Broker
# Start Zookeeper
bin/zookeeper-server-start.sh config/zookeeper.properties

# Start Kafka broker
bin/kafka-server-start.sh config/server.properties

4. Create a Kafka Topic
bin/kafka-topics.sh --create --topic test-topic --bootstrap-server localhost:9092 --partitions 3 --replication-factor 1

5. Produce & Consume Messages
# Producer
bin/kafka-console-producer.sh --topic test-topic --bootstrap-server localhost:9092

# Consumer
bin/kafka-console-consumer.sh --topic test-topic --from-beginning --bootstrap-server localhost:9092

🎯 Kafka Interview Prep

📘 This repo includes a comprehensive Kafka Interview Guide (80+ Q&A with detailed answers) covering:

Basics – Core concepts, architecture, partitions, consumer groups

Intermediate – Replication, ISR, offsets, delivery semantics

Advanced – Transactions, KRaft, scaling, monitoring, security

Scenarios – Troubleshooting, consumer lag, broker failure, DR

Admin/DevOps – Upgrades, partition reassignment, metrics, backup & restore

👉 Download the PDF from interview-prep/
 folder.

🔧 Useful Scripts

Cluster health check

Topic creation & deletion automation

Consumer lag monitoring

Backup & restore topics

Partition reassignment

👉 See scripts/
.

📊 Monitoring Kafka

JMX Metrics

Prometheus + Grafana dashboards

Kafka Manager / Confluent Control Center

🔒 Security

TLS/SSL encryption setup

SASL authentication (PLAIN, SCRAM, Kerberos)

Role-based access with ACLs

📚 References

Apache Kafka Official Docs

Confluent Kafka

Kafka GitHub Repo

👨‍💻 Author

Venkata Subrahmanyeswarao Karri
Database Architect | 13+ Years Experience | MongoDB & Kafka Expert
