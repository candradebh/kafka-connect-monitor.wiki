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
