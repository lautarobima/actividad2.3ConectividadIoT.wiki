# 1. Descripción del diseño


## i. Tipo de red
Se utilizó una WLAN en cada una de las zonas de interés (embalses donde se busca estudiar los niveles de agua y variables climáticas), en donde el dispositivo IoT inalámbricamente se conectaba a un access point, el cual hace de gateway IoT para luego llevar la información a través de una MAN a la nube (la nube siendo WAN) y de esa manera poder hacerle llegar los datos al cliente (observador).

## ii. Protocolos utilizados
Se utilizó MQTT como se propuso en la documentación del problema para poder transportar la información de los nodos que funcionan como publicadores al receptor de esta información, el broker, que viene siendo el servidor que recibe toda la información y luego se la pasa al servidor web para que pueda mostrar la información (en el diseño propuesto se usa un servidor como broker y servidor web al mismo tiempo y no se dividen en dos entes separados).

También es importante remarcar que en Cisco Packet Tracer no se pueden usar los datos que se reciben por MQTT para luego mostrarlos de otras formas (en este caso en una página web), por ende, no se tiene ninguna forma de suscripción a los datos que se reciben por el broker, aunque en un entorno real (o un simulador que permitiera hacer uso de estos datos) claramente se usaría la plataforma que provea los dashboards como un suscriptor del broker.

Los topics que se usaron se dividieron por zona, se usó "sabanacentro/" + el nombre de la localidad, por ejemplo, "sabanacentro/Tominé" y por cada variable diferente que se da, tienen un topic diferente, por ejemplo, "sabanacentro/Muña/temp_c".

En cuanto a los demás protocolos que se usaron para el correcto funcionamiento de la red: Se usaron routing estático y asignación de IP estática para hacer más rápida la configuración de la red, ya que protocolos de enrutamiento y DHCP no eran requisitos. También se usó DNS para poder acceder a la página web hosteada en la nube.

## iii. Diagrama del ecosistema IoT
Por cada una de las locaciones de interés se tiene una estructura donde se tiene el dispositivo IoT (nodo que funciona como publicador), el cual se conecta con el gateway IoT.

![Nodos](https://github.com/lautarobima/actividad2.3ConectividadIoT/blob/main/img/nodos.png)

El gateway manda la información recibida por el nodo hacia la internet para llegar a la plataforma IoT.

![MAN](https://github.com/lautarobima/actividad2.3ConectividadIoT/blob/main/img/MAN.png)

Mientras que en la plataforma un servidor que funciona como broker recibe la información de los nodos publicadores y luego se la da a los dispositivos que están suscritos a este (en este caso ninguno, pero en un mejor simulador se utilizaría un servidor HTTP aparte, el cual haga uso de estos datos), para luego estos datos poder ser visualizados por observadores (clientes) por medio de una pagina web.

![Cloud](https://github.com/lautarobima/actividad2.3ConectividadIoT/blob/main/img/Cloud.png)