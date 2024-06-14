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