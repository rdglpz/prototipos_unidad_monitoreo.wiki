# Servidor Web para el Estudio de Zonas Metropolitanas
---



El proyecto consiste en investigar, documentar e implementar un servidor web de recolección, almacenamiento y visualización que funcione como instrumento para estudiar fenómenos de las metrópolis. El presente trabajo se enfocará estudiar los niveles de contaminantes que son emitidos diariamente en la zona metropolitana. Debido a que en la actualidad es un gran problema el nivel de contaminantes que hay en el aire, así como la expedición de contaminantes es nociva para la salud. Se de desarrollar un servidor web capaz de almacenar grandes cantidades de datos, y sea capaz de presentar los datos mediante una página web, con la ayuda de un GSBD, lenguajes de programación como HTML, JavaScript.


## Marco Teórico
---

###Servidor Web
Un servidor Web es un programa que utiliza el protocolo de transferencia de hiper texto, HTTP (Hypertext Transfer Protocol), para servir los archivos que forman páginas Web a los usuarios, en respuesta a sus solicitudes, que son reenviados por los clientes HTTP de sus computadoras. Este se encarga de gestionar de manera óptima, cualquier aplicación en el lado del servidor, por medio de conexiones bidireccionales y unidireccionales, síncronas o asíncronas, los servidores web surgieron, por la necesidad de estandarizar la comunicación entre diferentes lenguajes de programación o plataformas.


### Gestor Base de Datos

El gestor de datos es un sistema de software invisible para el usuario final, compuesto por un lenguaje de definición de datos, un lenguaje de manipulación y de consulta, que puede trabajar a distintos niveles. Tanto almacenar, modificar y acceder a la información como realizar consultas y hacer análisis para generar informes.

#### MySQL

MySQL es un sistema de administración de bases de datos (Database Management System, DBMS) para bases de datos relacionales. MySQL es una de las base de datos más importantes actualmente en el mercado. Podemos definir a MySQL, como un gestor de base de datos relacional, multiusario y multihilo. Usada para mover grandes cantidades de información, muchos proyectos en Internet como Facebook o Twitter nacieron con este SGBD.


#### Cassandra DB

Cassandra DB ofrece un nivel muy elevado de compatibilidad para los clústeres que abarcan múltiples centros de datos, con la replicación asíncrona sin maestro, lo que permite operaciones de baja latencia para todos los clientes. Aunque uno de sus puntos fuertes es el rendimiento. Apache Cassandra está diseñada para ser ágil y estar siempre disponible para cualquier demanda procedente del internet de las cosas, la web y aplicaciones móviles, proporcionando a los negocios el respaldo necesario y a sus clientes un servicio óptimo.


## Materiales y Requerimientos

### Hardware
	
	Raspberry Pi 3
    Sensor DHT11
    MicroSD

### Software
    Debian GNU/Linux
    Apache Cassandra 3.0
    OpenJDK 8
    Python 2.7
    Apache 2
    Php 7.0
    Mysql
    Php Driver Python
    Php Driver Cassandra DB
    Arduino Uno
    ESP2866
    Protoboard
    
    
### Desarrollo: Instalación de la paquetería

#### Instalación del Sistema Operativo 

1. descargamos Raspbian de la página Web de Raspberry-Pi.
2. Seleccionamos Raspbian Stretch with desktop and recommended software, en la opción Download ZIP.
3. Descargamos Etcher el que corresponda a su sistema operativo, de la pagina Web de Etcher
4. Instalamos y ejecutamos Etcher.
5. Seleccionamos la imagen descargada anteriormente que corresponde Raspbian.
6. Seleccionamos la unidad que corresponde con nuestra tarjeta microSD.
7. Hacemos click en Burn!
8. Ya tendremos lista la microSD para instalar el sistema operativo.
9. Encendemos la Raspberry Pi.
10. Nos aparecerá el sistema disponible para instalar, seleccionamos y procedemos a instalar.

#### Servidor Apache

Antes de la instalación debemos tener actualizada la placa de desarrollo.

	sudo apt update
	sudo apt upgrade
	sudo apt update
	
Una vez acuatilzada la Raspberry Pi, instalaremos Apache.

	sudo apt install apache2






```
sudo apt update  
sudo apt upgrade  
sudo apt update 
```







