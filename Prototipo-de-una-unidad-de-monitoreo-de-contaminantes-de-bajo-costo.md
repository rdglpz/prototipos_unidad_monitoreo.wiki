


# Prototipo de una unidad de monitoreo de contaminantes de bajo costo
![Unidad de monitoreo](http://www.tpenlace.mx/BackPortalEnlace/portales/images/blog/solEnl/84/84.jpg)
Unidad de monitoreo
    
## Introducción 

Sabemos de antemano que los contaminantes emitidos por las distintas áreas de una metrópoli dañan considerablemente la calidad del aire y si no se tiene un control de estos contaminantes afectará el calentamiento global provocando así  la generación de más problemas para el planeta tierra.

Es por eso que se implementará un prototipo de una unidad de monitoreo de contaminantes (en específico PM 2.5 y contaminación lumínica) para las metrópolis, este prototipo será de bajo costo para que sea de fácil adquisición.

El prototipo recibirá los datos de contaminantes de la zona para posteriormente guardarlos en una base de datos local para poder analizarlos.


## Objetivo general:

 - [ ] Diseñar una unidad de monitoreo de contaminantes de bajo costo, es decir un prototipo funcional que registre los datos, transmita y guarde datos en un servidor en una red local mediciones registradas por un sensor de contaminantes.

## Marco teórico

**Metrópoli:** ->Sustituir pro  Zona Metropolitana 
Este concepto es utilizado para nombrar a una ciudad principal de una provincia o de un estado respectivamente.

**PM 2.5:**
El PM 2.5 es el material particulado respirable que está presente en la atmósfera de las ciudades ya sea en forma sólida o líquida, es decir, que puede presentarse como polvo, cenizas, hollín, partículas metálicas, cemento y polen, entre otras.
Se puede clasificar, según su tamaño, en dos grupos principales. A las de diámetro aerodinámico igual o inferior a los 10 μm o 10 micrómetros (1 μm corresponde a la milésima parte de un milímetro) se las denomina PM10 y a la fracción respirable más pequeña, PM2,5.

**Arduino:**
Arduino es una plataforma relacionada con prototipos electrónica que es de código abierto (open-source) basada en hardware y software que son flexibles y por lo tanto fáciles de utilizar. Está pensado para artistas, diseñadores, como hobby y para cualquiera interesado en crear objetos o entornos interactivos, es decir, todo lo relacionado con programación orientada a objetos.

**Módulo WiFi ESP8266:**
El módulo ESP8266 es un chip de bajo costo que utiliza Wi-Fi le cual cuenta con una pila TCP/IP completa al igual que un microcontrolador, es fabricado por Espressif.
Sensor PM 2.5 by Plantlower:
Es un sensor el cual percibe en tiempo real, la medición confiable de concentraciones de polvo PM2.5! (PM2.5 se refiere a partículas que son 2.5 micrones o más pequeño en diámetro.) Este sensor utiliza dispersión láser para irradiar partículas en suspensión en el aire, luego se acumula dispersando la luz para obtener la curva de dispersión de la luz cambia con el tiempo. El cual puede ser relacionado con distintos microcontroladores.

**NodeMcu**
NodeMCU (Unidad Microcontroladora de Nodos) es un entorno de desarrollo de hardware y software de código abierto que está construido en torno de un sistema en chip (SoC) barato llamado ESP8266. El ESP8266, diseñado y fabricado por Espressif Systems , contiene todos los elementos cruciales de las computadoras modernas: CPU, RAM, red (wifi) e, incluso, un sistema operativo y un SDK modernos.

**Cloudino:**
Es una  plataforma para el Internet de las Cosas de código abierto, desarrollada y mantenida por INFOTEC (Centro de Investigación del CONACYT), que te permite conectar a Internet diferentes microcontroladores (Atemel AVR, PIC, Intel Edison, etc).

## Desarrollo

Para llevar a cabo la construcción de éste prototipo de bajo costo se opta por el uso de las tarjetas de desarrollo como lo son Arduino y Raspberry Pi, ya que son microcontroladores  que pueden conectarse a una red de sensores de bajo costo y ser programados con facilidad por medio de una PC. 

La plataforma Cloudino nos permitirá conectar estos microcontroladores  a internet a través del módulo Wifi, esto de una forma simple y transparente.

A continuación se explicará el desarrollo implementado

En primer lugar, se requiere crear una cuenta e iniciar sesión en la plataforma, donde encontrará una sección de configuración para gestionar los dispositivos Cloudino.

Del lado izquierdo del panel, seleccione el menú "Devices" y haga clic en la opción "Add Device". Introduzca un nombre, descripción y tipo de hardware. En este caso, utilizaremos un Arduino Uno. Haga clic en "Submit" para dar de alta el dispositivo. Se puede registrar la cantidad de dispositivos que se desee.

Después del registro del dispositivo, se mostrarán varias secciones que permitirán configurarlo, controlarlo y programarlo. Así como asociarlo a nuestro conector WiFi de Cloudino.

![enter image description here](https://lh3.googleusercontent.com/tu60PNXfni1k0OCbQxzwrRyyK9DivLSQpXO7eQYjWPcKr4WOyrtcO-EEU3BibO9Gh114h_XsQHKf)Cloudino

### Firmware
Posterior de haber creado una cuenta, se procede a descargar el firmware (Cloudino.bin) más reciente proporcionado por  [Cloudino](http://www.cloudino.io/) que será subido al módulo **ESP8266** para nuestro caso será el NodeMcu, esto se hará con el software *NodeMcu firmware programmer* el cual nos permite cargar un nuevo firmware en el dispositivo para que así podamos tener el acceso a Cloudino y poder controlar desde internet nuestro microcontrolador (en este caso Arduino).

### Configuración de Cloudino
Una vez subido al firmware y registrado un dispositivo en el portal de Cloudino , se realiza la configuración de Cloudino, para ello nos conectaremos a la red Wifi que genere nuestro módulo. 

> **El SSID de la red WiFi es el número de serie del conector WiFi de Cloudino y se crea sin contraseña**

Ya que se este conectado a la red antes mencionada, nos aparecerá un panel de configuración. En caso de que esto no suceda, puede acceder al panel utilizando un navegador web con la dirección IP **192.168.4.1**.

![enter image description here](https://fiware-training.readthedocs.io/es_MX/latest/sensores/images//cdn_09.png)

Para hacer la asociación de nuestro conector WiFi de Cloudino se  accede a la opción "Cloudino Cloud Configuration" que se encuentra en el submenú "Server Configuration" / "Cloudino Server". Para ello se requiere copiar y pegar el token de autenticación (Auth Token) en el campo "Auth Token" y seleccionar la opción "True" en el campo "Active". Posteriormente haga clic en el botón "Save".

![enter image description here](https://lh3.googleusercontent.com/WMticMjevzugbmi0dPWH_DLHCQYjvm8QrrI3doR8RmRinc-LzYxK7OWNAV_hFS7_s0HZGwL8uBHV)

Por último, se debe configurar el conector WiFi de Cloudino para tener acceso a internet a través de una red WiFi para que envíe datos a la plataforma Cloudino. Para ello, vaya al menú "WiFi Configuration", escanee las redes WiFi disponibles y conéctese a la que desee.

![enter image description here](https://lh3.googleusercontent.com/8d_zK-4UGGft9ANaUlT367XqxkNVoZF6TeocieP9gTtnrn76hSKi3wSjFRp2Z4ZESBH1ryu6Fex3)

> **Al finalizar este proceso es importante verificar la conectividad exitosa**

### Compilación de subida de códigos:

En el área de codificación del "Sketch" puede escribir el código para controlar el Arduino, el conector WiFi de Cloudino y los sensores para el monitoreo remoto de la calidad del aire.

La sintaxis del código se basa en la API (Interfaz de programación de aplicaciones) de Cloudino que es una variante de Arduino, lo que facilita la adopción por parte de antiguos y nuevos usuarios de Arduino.

![enter image description here](https://lh3.googleusercontent.com/-U0J28Fv8dHTl3sNofpofaSdQDR0-ro_lb7iUrdt2xpyyiHxevu-RSU0Qp1UJdrYLzxyUQNlNrGn)

### Conexión del conector Wifi-Cloudino con Arduino
Para finalizar se procede a realizar la conexión entre nuestro conector Wifi Cloudino con nuestro microcontrolador Arduino.

![enter image description here](https://github.com/Cloudino/Cloudino-Doc/raw/master/Cloudino_Arduino_Connection.png)

Una vez se tenga la conexión se procede a subir el sketch deseado a implementar.

Al finalizar la subida de código aparecerá el siguiente mensaje:

![enter image description here](https://lh3.googleusercontent.com/gI2u092aB1317WeBZKM8BzaDtYgWrfdNY5-269HnqcqstBcXDZtCe-pxP5OO2j58eTrBj1LQHbAx)
