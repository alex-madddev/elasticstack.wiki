
### Estado de Elasticsearch


    curl "localhost:9200"


### Estado de cluster

   
    curl -X GET "localhost:9200/_cluster/health?pretty"
  

### Verificar el uso de CPU, memoria y tareas:

 
    top


### Verificar puertos o si en dado caso se requiere verificar la conexion de kibana mediante su puerto

    telnet localhost <PUERTO>


### Verificar estado de servicios (logstash, filebeat, metricbeat):


    systemctl status <SERVICIO>


### Reiniciar servicios (logstash, filebeat, metricbeat):


    sudo systemctl restart <SERVICIO>


### Parar servicios (logstash, filebeat, metricbeat):


    sudo systemctl stop <SERVICIO>
    sudo systemctl disable <SERVICIO>


### Revisar logs en tiempo real de logstash

 
    sudo journalctl -u logstash --since "YYYY-MM-DD HH:mm"
  

### Revisar logs en tiempo real de filebeat

    sudo journalctl -u filebeat --since "YYYY-MM-DD HH:mm"

### Limpiar cache

    sudo sync

    sudo sysctl -w vm.drop_caches=3


