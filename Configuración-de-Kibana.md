1. Utiliza el token de inscripción para configurar Kibana:

    ```bash
    ./bin/kibana-setup --enrollment-token <TOKEN_GENERADO>
    ```

Reemplaza `<TOKEN_GENERADO>` con el token que obtuviste en el elasticsearch.

2. Abrir kibana.yml

    ```bash
    nano config/kibana.yml
    ```

3. Agregar host y puerto

    ```bash
    server.port: 5601
    server.host: "0.0.0.0"
    ```
