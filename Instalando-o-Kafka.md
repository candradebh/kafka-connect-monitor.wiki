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


## Serviços Linux

### confluent-zookeeper 
Crie o arquivo de serviço: 
`sudo vi /etc/systemd/system/confluent-zookeeper.service`

Adicione o conteudo abaixo:
<pre>
[Unit]
Description=Apache Kafka - ZooKeeper
Documentation=http://docs.confluent.io/
After=network.target
[Service]
Type=simple
ExecStart=/var/lib/confluent-7.2.8/bin/zookeeper-server-start /var/lib/confluent-7.2.8/etc/kafka/zookeeper.properties
ExecStop=/var/lib/confluent-7.2.8/bin/zookeeper-server-stop
LimitNOFILE=100000
TimeoutStopSec=180
Restart=no
[Install]
WantedBy=multi-user.target
</pre>


### confluent-kafka 
Crie o arquivo de serviço: 
`sudo vi /etc/systemd/system/confluent-kafka.service`

Adicione o conteudo abaixo:
<pre>

[Unit]
Description=Apache Kafka - broker
Documentation=http://docs.confluent.io/
After=network.target confluent-zookeeper.target
[Service]
Type=simple
ExecStart=/var/lib/confluent-7.2.8/bin/kafka-server-start /var/lib/confluent-7.2.8/etc/kafka/server.properties
ExecStop=/var/lib/confluent-7.2.8/bin/kafka-server-stop
LimitNOFILE=1000000
TimeoutStopSec=180
Restart=no
[Install]
WantedBy=multi-user.target

</pre>



### confluent-schema-registry 
Crie o arquivo de serviço: 
`sudo vi /etc/systemd/system/confluent-schema-registry.service`

Adicione o conteudo abaixo:
<pre>

[Unit]
Description=RESTful Avro schema registry for Apache Kafka
Documentation=http://docs.confluent.io/
After=network.target confluent-kafka.target
[Service]
Type=simple
Environment="LOG_DIR=/var/log/confluent/schema-registry"
ExecStart=/var/lib/confluent-7.2.8/bin/schema-registry-start /var/lib/confluent-7.2.8/etc/schema-registry/schema-registry.properties
TimeoutStopSec=180
Restart=no
[Install]
WantedBy=multi-user.target

</pre>


### confluent-kafka-connect
Crie o arquivo de serviço: 
`sudo vi /etc/systemd/system/confluent-kafka-connect.service`

Adicione o conteudo abaixo:
<pre>
[Unit]
Description=Apache Kafka Connect - distributed
Documentation=http://docs.confluent.io/
After=network.target confluent-kafka.target
[Service]
Type=simple
ExecStart=/var/lib/confluent-7.2.8/bin/connect-distributed /var/lib/confluent-7.2.8/etc/kafka/connect-distributed.properties
TimeoutStopSec=180
Restart=no
[Install]
WantedBy=multi-user.target
</pre>

**Edite o arquivo abaixo para alocar 6g memoria**
`sudo vi /var/lib/confluent-7.2.8/bin/connect-distributed`

**Adicionar a linha:**
`java-pts 6G`

### AKHK - Front End 

Essa é uma aplicação front end, mais detalhes consulte a pagina deles https://github.com/tchiotludo/akhq
Crie a pasta akhk em /var/lib/akhk, baixe o Jar dentro dessa pasta e crie um arquivo denominado **application.yml** e cole o conteudo abaixo: 

<pre>
micronaut:
  security:
    enabled: true
    token:
      jwt:
        signatures:
          secret:
            generator:
              secret: pleasechangeme

  
akhq:
  
  # list of kafka cluster available for akhq
  connections:
    my-cluster-plain-text: # url friendly name for the cluster (letter, number, _, -, ... dot are not allowed here)
      properties: # standard kafka properties (optional)
        bootstrap.servers: "localhost:9092"
      schema-registry:
        url: "http://localhost:8081" # schema registry url (optional)
      connect:
        - name: connect-1
          url: "http://localhost:8083"
      
      
      # Ui Cluster Options (optional)
      ui-options:
        topic:
          default-view: ALL  # default list view (ALL, HIDE_INTERNAL, HIDE_INTERNAL_STREAM, HIDE_STREAM). Overrides default
          skip-consumer-groups: false # Skip loading consumer group information when showing topics. Overrides default
          skip-last-record: true  # Skip loading last record date information when showing topics.  Overrides default
          show-all-consumer-groups: true # Expand list of consumer groups instead of showing one. Overrides default.
        topic-data:
          sort: NEWEST # default sort order (OLDEST, NEWEST) (default: OLDEST).  Overrides default
          date-time-format: ISO # format of message timestamps (RELATIVE, ISO) (default: RELATIVE)

  pagination:
    page-size: 25 # number of elements per page (default : 25)
    threads: 16 # Number of parallel threads to resolve page

  # Configure avro-to-json serializer
  avro-serializer:
    json.serialization.inclusions: # ObjectMapper serialization inclusions used for avro-to-json conversion for display in the UI.
    # Supports Enums in JsonInclude.Include from Jackson library
      - NON_NULL


  # Topic display data options (optional)
  topic-data:
    size: 50 # max record per page (default: 50)
    poll-timeout: 1000 # The time, in milliseconds, spent waiting in poll if data is not available in the buffer.
    kafka-max-message-length: 1000000 # Max message length allowed to send to UI when retrieving a list of records in bytes.

  # Ui Global Options (optional)
  ui-options:
    topic:
      default-view: ALL  # default list view (ALL, HIDE_INTERNAL, HIDE_INTERNAL_STREAM, HIDE_STREAM). Overrides default
      skip-consumer-groups: false # Skip loading consumer group information when showing topics. Overrides default
      skip-last-record: true  # Skip loading last record date information when showing topics.  Overrides default
      show-all-consumer-groups: true # Expand list of consumer groups instead of showing one. Overrides default.
    topic-data:
      sort: NEWEST # default sort order (OLDEST, NEWEST) (default: OLDEST).  Overrides default

</pre>

Agora crie o serviço do linux que irá rodá-lo: 
`sudo vi /etc/systemd/system/akhk.service`

Adicione o conteudo abaixo: 
<pre>
[Unit]
Description=Kafka UI Application

[Service]
ExecStart=/usr/bin/java -Dmicronaut.config.files=/var/lib/akhk/application.yml -jar /var/lib/akhk/akhq-0.24.0-all.jar
Restart=always

# Adicione outras configurações conforme necessário
[Install]
WantedBy=multi-user.target

</pre>

Serviço rodando basta acessá-lo pelo link http://10.90.0.35:8080/

### Recarregar, cadastrar, monitorar os serviços

Recarregar serviços: 

 sudo systemctl daemon-reload

==== Habilitando os servicos criados ====
 
<pre>
sudo systemctl enable confluent-zookeeper
sudo systemctl enable confluent-kafka
sudo systemctl enable confluent-schema-registry
sudo systemctl enable confluent-kafka-connect
sudo systemctl enable akhk
</pre>
 
==== Inicando os serviços ==== 
<pre>
sudo systemctl start confluent-zookeeper
sudo systemctl start confluent-kafka
sudo systemctl start confluent-schema-registry
sudo systemctl start confluent-kafka-connect
sudo systemctl start akhk
</pre>

==== Verificando os serviços ==== 
<pre>
sudo systemctl status confluent-zookeeper
sudo systemctl status confluent-kafka
sudo systemctl status confluent-schema-registry
sudo systemctl status confluent-kafka-connect
sudo systemctl status akhk
</pre>

==== Pausando os serviços ==== 
<pre>
sudo systemctl stop confluent-zookeeper
sudo systemctl stop confluent-kafka
sudo systemctl stop confluent-schema-registry
sudo systemctl stop confluent-kafka-connect
sudo systemctl stop akhk
</pre>
