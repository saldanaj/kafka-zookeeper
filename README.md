# Kafka-Zookeeper Docker Environment

A complete Apache Kafka development environment using Docker Compose, including Zookeeper, Kafka Broker, Schema Registry, and Kafka UI for easy management and monitoring.

## What's Included

This Docker Compose setup provides:

- **Apache Kafka**: A distributed streaming platform for building real-time data pipelines
- **Zookeeper**: Coordination service for distributed applications (required by Kafka)
- **Schema Registry**: Centralized repository for managing Avro schemas
- **Kafka UI**: Web-based interface for managing and monitoring Kafka clusters

## Services Overview

| Service | Port | Description |
|---------|------|-------------|
| Kafka Broker | 9092 | Main Kafka broker for external connections |
| Zookeeper | 2181 | Coordination service for Kafka |
| Schema Registry | 8081 | REST API for managing schemas |
| Kafka UI | 8085 | Web interface for Kafka management |

## Prerequisites

- [Docker](https://docs.docker.com/get-docker/) installed on your system
- [Docker Compose](https://docs.docker.com/compose/install/) installed on your system

## Quick Start

1. **Clone this repository:**
   `ash
   git clone <repository-url>
   cd kafka-zookeeper
   `

2. **Start the environment:**
   `ash
   docker-compose up -d
   `

3. **Verify all services are running:**
   `ash
   docker-compose ps
   `

4. **Access Kafka UI:**
   Open your browser and navigate to [http://localhost:8085](http://localhost:8085)

## Usage

### Creating Topics

You can create Kafka topics using the Kafka UI web interface or via command line:

`ash
# Using docker exec to run kafka commands
docker exec -it kafka-broker kafka-topics --create --topic my-topic --bootstrap-server localhost:9092 --partitions 1 --replication-factor 1
`

### Producing Messages

`ash
# Start a console producer
docker exec -it kafka-broker kafka-console-producer --topic my-topic --bootstrap-server localhost:9092
`

### Consuming Messages

`ash
# Start a console consumer
docker exec -it kafka-broker kafka-console-consumer --topic my-topic --bootstrap-server localhost:9092 --from-beginning
`

### Listing Topics

`ash
# List all topics
docker exec -it kafka-broker kafka-topics --list --bootstrap-server localhost:9092
`

## Configuration Details

### Kafka Configuration
- **Broker ID**: 1
- **External Port**: 9092 (for applications running on host)
- **Internal Port**: 29092 (for inter-container communication)
- **Replication Factor**: 1 (suitable for development)

### Zookeeper Configuration
- **Client Port**: 2181
- **Tick Time**: 2000ms

### Schema Registry Configuration
- **Host Name**: schema-registry
- **Listeners**: http://0.0.0.0:8081
- **Kafka Store**: Connected to internal Kafka broker

## Connecting from Applications

### From Host Machine (localhost)
Use localhost:9092 as your bootstrap server when connecting from applications running on your host machine.

### From Docker Containers
Use kafka-broker:29092 as your bootstrap server when connecting from other Docker containers in the same network.

## Stopping the Environment

`ash
# Stop all services
docker-compose down

# Stop and remove volumes (this will delete all data)
docker-compose down -v
`

## Troubleshooting

### Check Service Logs
`ash
# View logs for all services
docker-compose logs

# View logs for a specific service
docker-compose logs kafka-broker
docker-compose logs zookeeper
docker-compose logs schema-registry
docker-compose logs kafka-ui
`

### Common Issues

1. **Port Conflicts**: Make sure ports 2181, 8081, 8085, and 9092 are not in use by other applications
2. **Memory Issues**: Kafka requires sufficient memory. Ensure Docker has at least 4GB RAM allocated
3. **Startup Order**: Services have dependencies. Use docker-compose up to ensure proper startup order

### Resetting the Environment

If you encounter issues, you can reset the entire environment:

`ash
docker-compose down -v
docker-compose up -d
`

## Development Tips

- Use Kafka UI at [http://localhost:8085](http://localhost:8085) for easy topic management and message browsing
- Monitor consumer lag and topic metrics through the web interface
- Use Schema Registry for managing Avro schemas in production-like scenarios
- Keep the environment running in the background for development work

## Production Considerations

This setup is designed for development and testing. For production use, consider:

- Increasing replication factor for fault tolerance
- Setting up proper security (SSL, SASL)
- Configuring persistent volumes for data retention
- Setting up monitoring and alerting
- Scaling to multiple brokers

## Contributing

Feel free to submit issues and enhancement requests!

## License

This project is licensed under the MIT License - see the LICENSE file for details.
