# Cadastrando connectores dos Clientes

A forma mais fácil de manter e cadastrar é utilizando uma ferramenta de API REST, eu utilizei o PostMan.

## Cliente 1

### Connector Postgres (source)
{POST} - http://10.90.0.35:8083/connectors
<pre>
{
  "name": "postgres-cliente-1",
  "config": {
    "connector.class": "io.debezium.connector.postgresql.PostgresConnector",
    "database.hostname": "127.0.0.1",
    "database.port": "5432",
    "database.user": "postgres",
    "database.password": "sa",
    "database.dbname": "smartquestion",
    "topic.prefix": "cliente1",
    "table.include.list": "public.atendimento,public.campoformulario,public.camporesposta,public.customfields,public.customfieldconfiguration,public.customfieldoption,public.customfieldvalue,public.empresa,public.formulario,public.grupopontoatendimento,public.grupopontoatendimentoponto,public.naoconformidade,public.opcaocampoenumeracao,public.ordemcampoformulario,public.ordemservico,public.planejamentovisita,public.planoacao,public.planoacao_naoconformidade,public.planoacao_ordemservico,public.planoacao_planejamentovisita,public.pontoatendimento,public.regional,public.resposta,public.statusatendimento,public.statusplanoacao,public.statusnaoconformidade,public.statusordemservico,public.tipocampoenumeracao,public.tiponaoconformidade,public.tipovisita,public.unidadeatendimento,public.usuario,public.versaoformulario",
    "plugin.name": "pgoutput",
    "publication.name": "publication_debezium",
    "topic.creation.default.partitions": "1",
    "topic.creation.enable": "true",
    "topic.creation.default.replication.factor": "1",
    "retention.ms": "1209600000",
    "tombstones.on.delete": "true",
    "include.schema.changes": "true",
    "key.converter": "io.confluent.connect.avro.AvroConverter",
    "value.converter" : "io.confluent.connect.avro.AvroConverter",
    "key.converter.schema.registry.url": "http://localhost:8081",
    "value.converter.schema.registry.url": "http://localhost:8081",
    "snapshot.mode": "initial",
    "snapshot.locking.mode": "none",
    "transforms": "route,unwrap",
    "transforms.route.type": "org.apache.kafka.connect.transforms.RegexRouter",
    "transforms.route.regex": "(.*)\\.public\\.(.*)",
    "transforms.route.replacement": "$1.$2",
    "transforms.unwrap.type": "io.debezium.transforms.ExtractNewRecordState",
    "transforms.unwrap.drop.tombstones":"false",
    "transforms.unwrap.delete.handling.mode": "rewrite",
    "transforms.unwrap.add.fields":"table,lsn",
    "heartbeat.interval.ms": "10000"
  }
}
</pre>

### Connector Bigquery
{POST} - http://localhost:8083/connectors
<pre>
{
    "name": "bigquery-cliente1",
    "config": {
        "connector.class": "com.wepay.kafka.connect.bigquery.BigQuerySinkConnector",
        "keySource": "JSON",
        "tasks.max": 1,
        "flush.size": "500",
        "batch.size": "200",
        "max.buffered.records": "5000",
        "max.retries": "10",
        "retry.backoff.ms": "3000",
        "tableWriteWait": "6000",
        "threadPoolSize": "10",
        "autoCreateTables": "true",
        "autoUpdateSchemas": "true",
        "key.converter": "io.confluent.connect.avro.AvroConverter",
        "value.converter" : "io.confluent.connect.avro.AvroConverter",
        "key.converter.schema.registry.url": "http://localhost:8081",
        "value.converter.schema.registry.url": "http://localhost:8081",
        "upsertEnabled": "true",
        "deleteEnabled": "true",
        "kafkaKeyFieldName": "kafkakey",
        "sanitizeTopics": "true",
        "sanitizeFieldNames": "true",
        "allBQFieldsNullable": "false",
        "allowNewBigQueryFields": "true",
        "allowBigQueryRequiredFieldRelaxation": "true",
        "allowSchemaUnionization": "true",
        "transforms": "dropPrefix",
        "transforms.dropPrefix.type": "org.apache.kafka.connect.transforms.RegexRouter",
        "transforms.dropPrefix.replacement": "$1",
        "errors.tolerance": "all",
        "errors.deadletterqueue.topic.replication.factor": 1,
        "errors.deadletterqueue.context.headers.enable":"true",
        "errors.log.enable":"true",
        "errors.log.include.messages":"true",
        "timePartitioningType": "DAY",
        "heartbeat.interval.ms": "3000",
        "session.timeout.ms": "60000",
        "auto.commit.enabled": "false",
        "mergeIntervalMs": "28800000",
        "task.shutdown.graceful.timeout.ms": "10800000",
        "nome.cliente": "cliente1",
        "project": "projectBigquery",
        "defaultDataset": "datasetBigquery",
        "keyfile": "<credenciais>",
        "topics.regex": "cliente1.*",
        "errors.deadletterqueue.topic.name":"dlq_bigquery_sink_cliente1",
        "transforms.dropPrefix.regex": "cliente1(.*)"
    }           
}
</pre> 


