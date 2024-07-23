Para instalar Metricbeat y Filebeat en Ubuntu, puedes seguir estos pasos. Ambos son útiles dependiendo de tus necesidades: **Metricbeat** recolecta métricas del sistema y servicios, mientras que **Filebeat** envía logs y archivos de log a Elasticsearch. Generalmente, es recomendable comenzar con **Filebeat** para tener visibilidad de los logs y luego añadir **Metricbeat** para monitoreo de métricas.

## Instalación de Filebeat

1. **Añadir la clave pública de Elastic:**
    ```bash
    wget -qO - https://artifacts.elastic.co/GPG-KEY-elasticsearch | sudo gpg --dearmor -o /usr/share/keyrings/elastic-keyring.gpg
    ```

2. **Instalar el transporte HTTPS para `apt`:**
    ```bash
    sudo apt-get install apt-transport-https
    ```

3. **Añadir el repositorio de Elastic a las fuentes de `apt`:**
    ```bash
    echo "deb [signed-by=/usr/share/keyrings/elastic-keyring.gpg] https://artifacts.elastic.co/packages/8.x/apt stable main" | sudo tee -a /etc/apt/sources.list.d/elastic-8.x.list
    ```

4. **Actualizar los paquetes e instalar Filebeat:**
    ```bash
    sudo apt-get update && sudo apt-get install filebeat
    ```

5. **Verificar el estado de Filebeat:**
    ```bash
    sudo systemctl status filebeat
    ```

6. **Configurar Filebeat:** Edita el archivo `/etc/filebeat/filebeat.yml` para configurar los módulos y salidas.

   6.1 **Configuración modo ENDPOINT:** 

      6.1.1 Se modifica el tipo de entrada, puerto, id, respuesta, url-target, logs:

      ```yaml
      - type: http_endpoint
        id: my-filestream-id
        enabled: true
        listen_address: 0.0.0.0
        listen_port: <HTTTP-PORT>
        url: "/"
        response_code: 200
        response_body: '{"status":"ok"}'
        paths:
          - /var/log/*.log
      ```
 
      6.1.2 Se comenta la salida por defecto a elasticsearch:
    
      ```bash
      # ---------------------------- Elasticsearch Output ----------------------------
      #output.elasticsearch:
        # Array of hosts to connect to.
        #hosts: ["localhost:9200"]
      ```
    
      6.1.3 Se descomenta la salida por defecto a logstash (si la IP es diferente se modifica):
    
      ```bash
      # ------------------------------ Logstash Output -------------------------------
      output.logstash:
        # The Logstash hosts
        hosts: ["localhost:5044"]
      ```

   6.2 **Configuración modo TCP y UDP:** 

      6.2.1 Se modifica el tipo de entrada, puerto, id, respuesta, url-target, logs:

      ```yaml
      - type: udp
        enabled: true
        host: "0.0.0.0:<PORT-UDP>"

      - type: tcp
        enabled: true
        host: "0.0.0.0:<PORT-TCP>"
      ```

      6.2.2 Revisar punto 6.1.2 y 6.1.3

7. **Reiniciar Filebeat para aplicar cambios:**
    
   ```bash
   sudo systemctl restart filebeat
   ```

Comandos necesarios y utiles para compilacion de filebeat 

   ```bash
   make
   make clean
   export GOARCH=amd64
   export GOOS=linux
   ```



## Instalación de Metricbeat

1. **Añadir la clave pública de Elastic:**
    ```bash
    wget -qO - https://artifacts.elastic.co/GPG-KEY-elasticsearch | sudo gpg --dearmor -o /usr/share/keyrings/elastic-keyring.gpg
    ```

2. **Instalar el transporte HTTPS para `apt`:**
    ```bash
    sudo apt-get install apt-transport-https
    ```

3. **Añadir el repositorio de Elastic a las fuentes de `apt`:**
    ```bash
    echo "deb [signed-by=/usr/share/keyrings/elastic-keyring.gpg] https://artifacts.elastic.co/packages/8.x/apt stable main" | sudo tee -a /etc/apt/sources.list.d/elastic-8.x.list
    ```

4. **Actualizar los paquetes e instalar Metricbeat:**
    ```bash
    sudo apt-get update && sudo apt-get install metricbeat
    ```

5. **Verificar el estado de Metricbeat:**
    ```bash
    sudo systemctl status metricbeat
    ```

6. **Configurar Metricbeat:** Edita el archivo `/etc/metricbeat/metricbeat.yml` para configurar los módulos y salidas.

7. **Reiniciar Metricbeat para aplicar cambios:**
    ```bash
    sudo systemctl restart metricbeat
    ```
