# Documentación de Inicialización de Elasticsearch, Kibana y Logstash

## Inicialización Automática con systemctl

Para inicializar **Elasticsearch**, **Kibana**, y **Logstash** como servicios del sistema utilizando `systemctl`, primero necesitas asegurarte de que los servicios están correctamente configurados y habilitados.

### Inicializar Servicios

- **Elasticsearch**:
    ```bash
    sudo systemctl restart elasticsearch
    ```

- **Kibana**:
    ```bash
    sudo systemctl restart kibana
    ```

- **Logstash**:
    ```bash
    sudo systemctl restart logstash
    ```

- **Filebeat**:
    ```bash
    sudo systemctl restart filebeat
    ```



### Verificar el Estado de los Servicios

Para verificar si los servicios están corriendo correctamente, utiliza los siguientes comandos:

- **Elasticsearch**:
    ```bash
    sudo systemctl status elasticsearch
    ```

- **Kibana**:
    ```bash
    sudo systemctl status kibana
    ```

- **Logstash**:
    ```bash
    sudo systemctl status logstash
    ```

- **Filebeat**:
    ```bash
    sudo systemctl status filebeat
    ```


### Ver Logs de los Servicios

Para ver los logs generados por los servicios, puedes utilizar `journalctl`:

- **Elasticsearch**:
    ```bash
    sudo journalctl -u elasticsearch --since "AAAA-MM-DD HH:mm"
    ```

- **Kibana**:
    ```bash
    sudo journalctl -u kibana --since "AAAA-MM-DD HH:mm"
    ```

- **Logstash**:
    ```bash
    sudo journalctl -u logstash --since "AAAA-MM-DD HH:mm"
    ```

- **Filebeat**:
    ```bash
    sudo journalctl -u filebeat --since "AAAA-MM-DD HH:mm"
    ```

### Levantar manualmente

Para levantar manualmente tanto elasticsearch como kibana seria ejecutando sus bin en los siguientes path:

/home/ubuntu/kibana-8.14.1/bin/kibana
/home/ubuntu/elasticsearch-8.14.1/bin/elasticsearch
