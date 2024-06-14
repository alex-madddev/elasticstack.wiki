1. Genera el token de inscripción en Elasticsearch:

    ```bash
    ./bin/elasticsearch-create-enrollment-token -s kibana
    ```

2. Abrir elasticsearch.yml

    ```bash
    nano config/elasticsearch.yml
    ```

3. Cambiar http a htpps
    ```bash
    xpack.security.enabled: false

    xpack.security.enrollment.enabled: false
    ```
