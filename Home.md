# Documentación del Stack de Elastic

## Descarga e Instalación de Elasticsearch

1. Descarga el archivo tar.gz de Elasticsearch:

    ```bash
    wget https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-8.14.1-linux-x86_64.tar.gz
    ```

2. Descarga el archivo sha512 para verificar la integridad del archivo:

    ```bash
    wget https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-8.14.1-linux-x86_64.tar.gz.sha512
    ```

3. Verifica la integridad del archivo descargado:

    ```bash
    shasum -a 512 -c elasticsearch-8.14.1-linux-x86_64.tar.gz.sha512
    ```

4. Extrae el contenido del archivo tar.gz:

    ```bash
    tar -xzf elasticsearch-8.14.1-linux-x86_64.tar.gz
    ```

5. Cambia al directorio de Elasticsearch:

    ```bash
    cd elasticsearch-8.14.1/
    ```

6. Inicia Elasticsearch:

    ```bash
    ./bin/elasticsearch
    ```

## Descarga e Instalación de Kibana

1. Descarga el archivo tar.gz de Kibana:

    ```bash
    curl -O https://artifacts.elastic.co/downloads/kibana/kibana-8.14.1-linux-x86_64.tar.gz
    ```

2. Verifica la integridad del archivo descargado:

    ```bash
    curl https://artifacts.elastic.co/downloads/kibana/kibana-8.14.1-linux-x86_64.tar.gz.sha512 | shasum -a 512 -c -
    ```

3. Extrae el contenido del archivo tar.gz:

    ```bash
    tar -xzf kibana-8.14.1-linux-x86_64.tar.gz
    ```

4. Cambia al directorio de Kibana:

    ```bash
    cd kibana-8.14.1/
    ```

5. Inicia Kibana:

    ```bash
    ./bin/kibana
    ```

## Configuración de Elasticsearch para Kibana

1. Genera el token de inscripción en Elasticsearch:

    ```bash
    ./bin/elasticsearch-create-enrollment-token -s kibana
    ```

## Configuración de Kibana

1. Utiliza el token de inscripción para configurar Kibana:

    ```bash
    ./bin/kibana-setup --enrollment-token <TOKEN_GENERADO>
    ```

Reemplaza `<TOKEN_GENERADO>` con el token que obtuviste en el paso anterior.

¡Y eso es todo! Ahora deberías tener Elasticsearch y Kibana instalados y configurados en tu sistema.
