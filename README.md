# Kafka + Kafbat Setup

This project provides a simple Docker Compose setup for running Apache Kafka and Kafbat (Kafka UI) locally. It includes scripts for entering the Kafka broker container and opening the Kafbat web interface.

## Contents
- `docker-compose.yml`: Defines the Kafka broker and Kafbat UI services.
- `scripts/enter-broker.sh`: Opens a shell inside the Kafka broker container.
- `scripts/open-kafbat.sh`: Opens the Kafbat UI in your default web browser.

## Usage

### 1. Start the Services
Run the following command in the project root to start Kafka and Kafbat:

```sh
docker-compose up -d
```

### 2. Enter the Kafka Broker
To open a shell inside the Kafka broker container:

```bash
sh scripts/enter-broker.sh
```

### 3. Open Kafbat UI
To open the Kafbat web interface in your browser:

```bash
sh scripts/open-kafbat.sh
```

Or manually visit [http://localhost:8080/](http://localhost:8080/).

## Configuration
- Kafka broker is exposed on port 9092 (host). When adding brokers to the Kafbat UI you need to use the internal port: 29092 since they use the same docker network.
- Kafbat UI is exposed on port 8080 (host).
- Kafka cluster is pre-configured for local development.

## Requirements
- Docker & Docker Compose
- macOS (for the provided scripts; adapt for other OS as needed)



