# Configurando do projeto kafka 

## Veja as configurações atuais

Esses tópicos são criados pelo serviço do kafka-connect ao ser inicializado, veja isso executando esse comando no terminal:
<pre>
kafka-topics --bootstrap-server localhost:9092 --describe --topic connect-configs
kafka-topics --bootstrap-server localhost:9092 --describe --topic connect-offsets
kafka-topics --bootstrap-server localhost:9092 --describe --topic connect-status
</pre>

## Tópicos internos sem limite de retenção 
Execute no terminal para atualizar essas configurações que indicam para o kafka jamais apagar esses topicos: 
<pre>
kafka-configs --bootstrap-server localhost:9092 --entity-type topics --entity-name connect-configs --alter --add-config retention.ms=-1
kafka-configs --bootstrap-server localhost:9092 --entity-type topics --entity-name connect-offsets --alter --add-config retention.ms=-1
kafka-configs --bootstrap-server localhost:9092 --entity-type topics --entity-name connect-status --alter --add-config retention.ms=-1
</pre>

Se possuir réplicas, adicione também o parâmetro '''min.insync.replicas=2'''