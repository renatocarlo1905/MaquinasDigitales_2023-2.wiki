# Interrupciones

1. Video del monitor serie mostrando el conteo de veces que se ha presionado el botón, usando el programa "IntButton". Se tiene que ver que se está presionando el botón.

https://user-images.githubusercontent.com/78717389/227341121-64d3219a-243d-4982-a1b8-16635f2e80e8.mp4

2. ¿Qué ventaja tienen las interrupciones contra el polling? ¿Por qué es más adecuado usarlas  para leer un botón?

La principal ventaja es que

3. Explicar qué es el rebote del botón (bouncig) y explicar sus técnicas de mitigación: Por software y por hardware.
(Opcional) Responder: ¿Cuál es la duración máxima default de una función que se invoca por interrupción en ESP32? ¿Se puede usar un Serial.println() dentro de un ISR?

4. Push del programa ```IntButton```


# MQTT

1. Captura con las pruebas de alcance del endpoint del servidor MQTT (Broker MQTT) de Amazon. Las pruebas se hacen desde la terminal del sistema operativo: 1) ping, 2) traceroute(Linux) o tracert(Windows) y 3) telnet. Explicar cuál es el propósito de cada una.

2. Captura del objeto Axolote_{tu_nombre} en la consola de administración de IoT Core.

3. Captura de la terminal serie donde se muestre que el ESP envía lecturas al servidor MQTT.

4. Captura del cliente de prueba de IoT Core leyendo los mensajes que llegan al servidor MQTT.

5. Video que muestre que se envía un mensaje desde el cliente de prueba hacia el tópico al que está suscrito el ESP. En la terminal serial debe verse que el ESP recibe el mensaje y lo despliega.
Push con el programa ```aws_mqtt```.