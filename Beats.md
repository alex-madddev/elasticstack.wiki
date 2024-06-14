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

7. **Reiniciar Filebeat para aplicar cambios:**
    ```bash
    sudo systemctl restart filebeat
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

## Configuración de Filebeat

### Ejemplo de configuración en `/etc/filebeat/filebeat.yml`:
```plaintext
filebeat.inputs:
- type: log
  enabled: true
  paths:
    - /var/log/*.log

output.elasticsearch:
  hosts: ["localhost:9200"]
  username: "elastic"
  password: "changeme"
```

## Configuración de Metricbeat

### Ejemplo de configuración en `/etc/metricbeat/metricbeat.yml`:
```plaintext
metricbeat.modules:
- module: system
  metricsets:
    - cpu
    - load
    - memory
    - network
  period: 10s
  hosts: ["localhost:9200"]

output.elasticsearch:
  hosts: ["localhost:9200"]
  username: "elastic"
  password: "changeme"
```

Estos pasos te permitirán instalar y configurar tanto Filebeat como Metricbeat en tu sistema Ubuntu.