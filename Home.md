# Información de contexto para primera sesión de trabajo

## Objeto 

Desarrollar un consumidor de los tickects para su explotación en la infraestructura de GCP usando Dataflow(BEAM).

## Requisitos

(a) El consumidor se desarrollará en Java por requisitos de la SDK de GCP y el "aplanamiento de tecnología" que propugna Versia Desarrollo Software.


(b) Se requiere la información en "raw" y lo más completa posible. Los escenarios de negocio que se están analizando se amplían continuamente por lo que toda la información en bienvenida.

(c) El consumidor será mantenido con los equipos involucrados en un SLA definido por las partes de Versia.

(d) "Fallar rápido". Se trata de obtener el consumidor lo antes posible por razones de negocio. Su perfección se podrá abordar mediante revisiones.

(e) Repositorio Github. El código del consumidor se albergará en este repositorio para una gestión ordenada de su evolución.
 
(f) Uso de tablas particionadas por fecha en Bigquery.
El consumidor citado más abajo lo incluye. Es clave el uso de esta técnica para un **explotación eficiente y económica** de Bigquery. 

Leer (Lectura obligada para los/las analistas de datos):

https://medium.com/myheritage-engineering/kafka-to-bigquery-load-a-guide-for-streaming-billions-of-daily-events-cbbf31f4b737

https://medium.com/google-cloud/bigquery-partitioning-with-beam-streams-97ec232a1fcc


## Información de Interés 

(1) Mecanismos de conexión.

https://cloud.google.com/blog/big-data/2016/09/apache-kafka-for-gcp-users-connectors-for-pubsub-dataflow-and-bigquery

(2) Código público soportado por google para consumidor java  para nuestro escenario.

https://github.com/apache/beam/blob/master/sdks/java/io/kafka/src/main/java/org/apache/beam/sdk/io/kafka/KafkaIO.java#L98

(3) Información de Dataflow y esquema de lo que vamos a hacer.

https://cloud.google.com/dataflow/?hl=es-419

(4) Información sobre Apache Beam.

https://beam.apache.org/

(5) Kafka Stream

https://kafka.apache.org/11/documentation/streams/


