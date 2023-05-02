# Interrupciones

1. **Video del monitor serie mostrando el conteo de veces que se ha presionado el botón, usando el programa "IntButton". Se tiene que ver que se está presionando el botón.**

<p align="center">
https://user-images.githubusercontent.com/78717389/228114057-3d79011a-b8e5-457c-b98f-a86b84e6b123.mp4
</p>

2. **¿Qué ventaja tienen las interrupciones contra el polling? ¿Por qué es más adecuado usarlas  para leer un botón?**

La principal ventaja es que la interrupción se ejecuta al momento, a diferencia del Polling. En el caso particular del botón, es más conveniente usar las interrupciones porque se trata de una interrupción de Hardware (el botón). Además, sin una interrupción habría que esperar a que se ejecute el código en proceso antes de reconocer que se ha apretado el botón, lo que podría a llevar a que ni siquiera reconociera que se ha apretado.

3. **Explicar qué es el rebote del botón (bouncig) y explicar sus técnicas de mitigación: Por software y por hardware.
¿Cuál es la duración máxima default de una función que se invoca por interrupción en ESP32? ¿Se puede usar un Serial.println() dentro de un ISR?**

El efecto de bouncing sucede por causas mecánicas propias del botón. Se puede solucionar por hardware usando un capacitor (filtros pasa-altas o pasa-bajas), mientas que por software la solución es con una función que verifique la diferencia entre el tiempo que pasa después de apretar el botón, esto para dar un margen de tiempo para que el bouncing no afecte cuando se verifique si el botón se ha apretado o no. <br> 

La duración máxima de una función que se invoca por interrupción en ESP32 es de aproximadamente 10 microsegundos (según espressif Interrupt allocation). Esto se debe a que la interrupción puede ocurrir en cualquier momento y puede ser necesario regresar al código principal lo más rápido posible para evitar posibles errores o retrasos. No se recomienda utilizar la función ```Serial.println()``` dentro de un ISR (Interrupt Service Routine) debido a que esta función es muy lenta y puede aumentar significativamente el tiempo de ejecución del ISR. Además, las funciones de Serial implican el uso de buffers y memoria dinámica que podrían generar conflictos al ejecutarse.

4. **Push del programa ```IntButton```**

<p align="center">
<img width="700" alt="Screen Shot 2023-03-23 at 14 37 44" src="https://user-images.githubusercontent.com/78717389/227350325-e9853ecb-882a-47f7-a743-64f227a4f61f.png">
</p>

# MQTT

1. **Captura con las pruebas de alcance del endpoint del servidor MQTT (Broker MQTT) de Amazon. Las pruebas se hacen desde la terminal del sistema operativo: 1) ping, 2) traceroute(Linux) o tracert(Windows) y 3) telnet. Explicar cuál es el propósito de cada una.**

* **Ping**: se usa para verificar si un dispositivo conectado a una red está disponible y responde a paquetes de red. Es simple y útil para solucionar problemas de conectividad y latencia. No siempre responde el comando (especialmente en base de datos).

<p align="center">
<img width="700" alt="Screen Shot 2023-03-27 at 20 31 21" src="https://user-images.githubusercontent.com/78717389/228112905-f709752a-3bcf-4b35-84a3-65f4a7b85063.png">
</p>

* **Traceroute**: se utiliza para rastrear la ruta que sigue un paquete de red desde un dispositivo de origen hasta un dispositivo de destino. El comando traceroute puede identificar la dirección IP de cada dispositivo en la ruta.

<p align="center">
<img width="700" alt="Screen Shot 2023-03-27 at 20 31 35" src="https://user-images.githubusercontent.com/78717389/228112923-c7ca1b59-277b-4fe6-b02c-7ee825ec5b2d.png">

</p>

* **Telnet**: es una programa de acceso remoto que permite a un usuario conectarse a un dispositivo de red y controlarlo como si estuviera conectado directamente a él. No es cifrado si no se usa protocolo SSH. 

<p align="center">
<img width="700" alt="Screen Shot 2023-03-27 at 20 31 43" src="https://user-images.githubusercontent.com/78717389/228112933-2bdf1d28-dcda-4865-8eff-bb3a3da82cb6.png">
</p>
No conectó al servidor porque no tenía la herramienta instalada :( 

2. **Captura del objeto Axolote_{tu_nombre} en la consola de administración de IoT Core.**

<p align="center">
<img width="700" alt="Screenshot 2023-05-02 at 17 14 43" src="https://user-images.githubusercontent.com/78717389/235804975-3795e75a-0c39-49ae-926d-b6b3d52ce40d.png">
</p>

3. **Captura de la terminal serie donde se muestre que el ESP envía lecturas al servidor MQTT.**

<p align="center">
<img width="700" alt="Screenshot 2023-05-02 at 17 17 27" src="https://user-images.githubusercontent.com/78717389/235805239-559b2e60-d76e-41bf-a220-49ad7405e650.png">
</p>

4. **Captura del cliente de prueba de IoT Core leyendo los mensajes que llegan al servidor MQTT.**

<p align="center">
<img width="700" alt="Screenshot 2023-05-02 at 17 14 43" src="https://user-images.githubusercontent.com/78717389/235800550-e0240fe6-9536-44f2-b631-65aaefc94cd4.png">
</p>

5. **Video que muestre que se envía un mensaje desde el cliente de prueba hacia el tópico al que está suscrito el ESP. En la terminal serial debe verse que el ESP recibe el mensaje y lo despliega. **

<p align="center">
https://user-images.githubusercontent.com/78717389/235805189-766a5b0d-e2d0-4c01-85b8-bf793c075981.mp4
</p>

6. **Push con el programa ```aws_mqtt```.**

<p align="center">
<img width="700" alt="Screenshot 2023-05-02 at 17 16 04" src="https://user-images.githubusercontent.com/78717389/235805119-6ef94577-eb2a-46be-9528-85e0685e3a8a.png">
</p>