# Sistema de Ingesta de Datos en Tiempo Real (Kafka + Postgres + Python (consumer))

## Sistema de ingesta de datos a través de un pipeline de procesamiento de datos en streaming en tiempo real, desplegado sobre Docker a través de Apache Kafka y PostgreSQL.

## De forma manual se introducen datos (transacciones bancarias ficticias) para a través de Kafka, captar el evento y registrarlo en la BBDD de Postgre.

## CREAR TOPIC
docker exec -it kafka_docker_v1-kafka-1 kafka-topics --create --topic transacciones-bancarias --bootstrap-server localhost:9092 --partitions 3 --replication-factor 1

docker exec -it kafka kafka-topics --create --topic transacciones-bancarias --bootstrap-server localhost:9092 --partitions 3 --replication-factor 1

## CREAR PRODUCTOR
docker exec -it kafka_docker_v1-kafka-1 kafka-console-producer --bootstrap-server localhost:9092 --topic transacciones-bancarias

docker exec -it kafka kafka-console-producer --bootstrap-server kafka:9092 --topic transacciones-bancarias

## CREAR CONSUMIDOR (otra terminal)
docker exec -it kafka_docker_v1-kafka-1 kafka-console-consumer -bootstrap-server localhost:9092 --topic transacciones-bancarias --from-beginning

## VER LISTA TOPICS creados
docker exec kafka_docker_v1-kafka-1 kafka-topics --list --bootstrap-server localhost:9092

## LOGS (consumer)
docker logs -f python-consumer

## CONSULTA BBDD
docker exec -it postgres psql -U admin -d transacciones_db -c "SELECT \* FROM transacciones;"

---

## SQL --> init-scripts--> scripts .sql de creación tablas de bbdd

## Python --> Data Ingestion Pipeline --> script .py para insertar datos en bbdd
