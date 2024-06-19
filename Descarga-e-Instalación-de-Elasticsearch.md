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

## Reducir el Uso de Memoria RAM en Elasticsearch
Ajustar las opciones de JVM:
Modifica el archivo jvm.options ubicado en el directorio config de Elasticsearch para ajustar los límites de memoria. Por ejemplo, establece ambos valores en 1 GB:
  
  ```bash
  -Xms1g
  -Xmx1g
  ```

Configurar el Garbage Collector:
Usa Garbage Collectors más eficientes, como G1GC. Asegúrate de que en jvm.options esté configurado correctamente:

```bash
-XX:+UseG1GC
```

Reducir el Caché de Fragmentos:
En el archivo elasticsearch.yml, puedes reducir el tamaño del caché de fragmentos:

```bash
indices.queries.cache.size: 10%
```

Deshabilitar las características no necesarias:
Si no necesitas ciertas funcionalidades, desactívalas para reducir el uso de memoria.

Para usos practicos y comienzo de desarrollo se deshabilitan caracteristicas de seguridad de X-Pack (autenticacion, autorizacion, permisos de configuracion de nuevos nodos, usuarios certificados y credenciales), esto en elasticsearch.yml:

```bash
xpack.security.enabled: false
xpack.security.enrollment.enabled: false
```


