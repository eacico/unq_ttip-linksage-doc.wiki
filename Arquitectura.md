# Arquitectura del proyecto
![architecture](https://github.com/eacico/unq_ttip-linksage-doc/blob/main/img/TTIP_LinkSage_Arquitecture.png)

## Web-Front
Proyecto desarrollado en Angular para la gestión de acceso a video-stream entre clientes. Utiliza Bootstrap y Material para diseño visual y WebRTC como protocolo para establecer la conexión de streaming.

## API
Desarrollada en Spring Boot. Contiene el modelo de datos que es servido como webservice REST y la instancia de websocket utilizada para el proceso de signaling de WebRTC. Para la persistencia del modelo se utiliza hibernate.

## Base de Datos
Como motor de base de datos se utiliza MySQL.