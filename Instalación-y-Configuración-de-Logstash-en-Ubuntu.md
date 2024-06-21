

## Paso 1: Añadir la clave pública de Elasticsearch
Este comando descarga y añade la clave pública necesaria para verificar los paquetes de Elasticsearch.
```bash
wget -qO - https://artifacts.elastic.co/GPG-KEY-elasticsearch | sudo gpg --dearmor -o /usr/share/keyrings/elastic-keyring.gpg
```

## Paso 2: Instalar el transporte HTTPS para `apt`
Este comando instala el paquete `apt-transport-https`, que permite a `apt` usar HTTPS para la descarga de paquetes.
```bash
sudo apt-get install apt-transport-https
```

## Paso 3: Añadir el repositorio de Elastic a las fuentes de `apt`
Este comando añade el repositorio de Elastic a la lista de fuentes de `apt`, configurando la clave de firma correcta.
```bash
echo "deb [signed-by=/usr/share/keyrings/elastic-keyring.gpg] https://artifacts.elastic.co/packages/8.x/apt stable main" | sudo tee -a /etc/apt/sources.list.d/elastic-8.x.list
```

## Paso 4: Actualizar los paquetes e instalar Logstash
Este comando actualiza la lista de paquetes disponibles e instala Logstash.
```bash
sudo apt-get update && sudo apt-get install logstash
```

## Verificar el estado de Logstash
Para verificar si Logstash está corriendo:
```bash
sudo systemctl status logstash
```

## Configuración de Input, Filter y Output en Logstash
La configuración se realiza en el archivo `/etc/logstash/conf.d/logstash.conf`.

### Ejemplos de configuración

Ejemplo para configuración de prueba basica:

```plaintext
input {
  beats {
    port => 5044
  }
}

filter {
  json {
    source => "message"
  }
}

output {
  elasticsearch {
    hosts => ["localhost:9200"]
    index => "filebeat-%{+YYYY.MM.dd}"
  }
  stdout {
    codec => rubydebug
  }
}
```

- **Input**: Define cómo y desde dónde Logstash recibe los datos. 
- **Filter**: Define cómo transformar o filtrar los datos entrantes.
- **Output**: Define dónde enviar los datos procesados.

Ejemplo especifico:

```plaintext
input {
  tcp {
    port => 5044
  }
}

filter {
  grok {
    match => { 
      "message" => "\$\$%{DATA:identifier}%{NUMBER:length:int},%{NUMBER:imei},%{WORD:command},%{NUMBER:event_code:int},%{NUMBER:latitude:float},%{NUMBER:longitude:float},%{GREEDYDATA:date},%{GREEDYDATA:status},%{GREEDYDATA:satellites:int},%{GREEDYDATA:gsm_signal:int},%{GREEDYDATA:speed:int},%{GREEDYDATA:direction:int},%{GREEDYDATA:hdop:float},%{GREEDYDATA:altitude:int},%{GREEDYDATA:mileage:int},%{GREEDYDATA:runtime:int},%{GREEDYDATA:base_station_info},%{GREEDYDATA:io_status},%{GREEDYDATA:analog_input},%{GREEDYDATA:assisted_event},%{GREEDYDATA:custom_data},%{GREEDYDATA:protocol_version:int},%{GREEDYDATA:fuel_percentage},%{GREEDYDATA:temperature_values},%{GREEDYDATA:max_acceleration:int},%{GREEDYDATA:max_deceleration:int}\*%{GREEDYDATA:checksum}"
    }
  }
}

output {
  stdout {
    codec => rubydebug
  }
}
```

## Reiniciar Logstash para aplicar cambios
Para aplicar los cambios después de modificar la configuración:
```bash
sudo systemctl restart logstash
```
## Ajustar Configuración de Logstash
### Ajustes en jvm.options
Configurar Tamaño del Heap de Java:
Abre el archivo jvm.options (ubicado generalmente en /etc/logstash/ o en el directorio de instalación de Logstash).
Ajusta los parámetros -Xms y -Xmx para definir el tamaño mínimo y máximo del heap de Java, respectivamente. Por ejemplo:
sh

```bash
-Xms1g
-Xmx1g
```
Esto asigna 1GB de RAM a Logstash. Ajusta según tus recursos disponibles.
