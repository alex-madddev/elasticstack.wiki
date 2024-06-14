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
