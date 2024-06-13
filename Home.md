Bienvenido a la documentacion del Elastic Stack



Crear Dockerfile:

Dockerfile
Copiar código
FROM docker.elastic.co/elasticsearch/elasticsearch:7.10.0
Construir la Imagen:

bash
Copiar código
sudo docker build -t my-elasticsearch .
Ejecutar el Contenedor:

bash
Copiar código
sudo docker run -d --name elasticsearch -p 9200:9200 -p 9300:9300 -e "discovery.type=single-node" my-elasticsearch
Verificar Instalación:

bash
Copiar código
curl -X GET "http://localhost:9200/"
