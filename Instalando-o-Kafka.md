## Requisitos
- Linux
- Java 11

## Serviços e Portas

zookepper: 2181
kafka: 9092
schemaRegistry: 8081
kafka-connect: 8083

## Instalação

Em um terminal linux execute os comandos abaixo: 

`wget  http://packages.confluent.io/archive/7.2/confluent-community-7.2.8.tar.gz`

`tar xzf confluent-community-7.2.8.tar.gz`

`sudo mv confluent-7.2.8 /var/lib/confluent-7.2.8`

`echo 'export CONFLUENT_HOME=/var/lib/confluent-7.2.8' >> ~/.bashrc`

`echo 'export PATH=$PATH:$CONFLUENT_HOME/bin' >> ~/.bashrc`

`source ~/.bashrc`

## Configurações 

`vi /var/lib/confluent-7.2.8/etc/kafka/server.properties`

Altere as linha: 
`log.dirs=/tmp/kafka-logs`

Editar o arquivo de configuração global do kafka-connect: 
`vi /var/lib/confluent-7.2.8/etc/kafka/connect-distributed.properties`

<pre>
# plugin.path=/usr/local/share/java,/usr/local/share/kafka/plugins,/opt/connectors,
plugin.path=/var/lib/confluent-7.2.8/share/java

# Configurações de tolerância a falhas e Dead Letter Queue
errors.tolerance=all
errors.deadletterqueue.topic.name=connect-dlq
errors.deadletterqueue.context.headers.enable=true

# Configurações de confirmação e intervalo de polling
consumer.auto.offset.reset=earliest
consumer.session.timeout.ms=10000
consumer.heartbeat.interval.ms=3000
consumer.max.poll.interval.ms=300000

# Ajuste das propriedades de conexão
producer.acks=all
producer.linger.ms=5
producer.max.in.flight.requests.per.connection=1


# Problema de RecordTooLargeException 20mb 
producer.max.request.size=20971520
producer.override.max.request.size=20971520

</pre>


## Conectores 

### JDBC

### Debezium
Referência: ref: https://debezium.io/documentation/reference/stable/install.html 
 
`wget https://repo1.maven.org/maven2/io/debezium/debezium-connector-postgres/2.5.1.Final/debezium-connector-postgres-2.5.1.Final-plugin.tar.gz`

`tar -xvf debezium-connector-postgres-2.5.1.Final-plugin.tar.gz --directory=/var/lib/confluent-7.2.8/share/java`

### BIGQUERY 
**Github:** https://github.com/confluentinc/kafka-connect-bigquery


