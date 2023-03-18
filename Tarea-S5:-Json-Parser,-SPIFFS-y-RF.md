# Json Parser y SPIFFS 

1. Captura de la prueba exitosa del sistema de archivos ```SPIFFS```:

<p align="center">
<img width="700" alt="Screen Shot 2023-03-16 at 14 48 47" src="https://user-images.githubusercontent.com/78717389/225749338-d49951dd-126d-431d-859b-4f1192ba6ba5.png">
</p>

2. ¿Para qué queremos un sistema de archivos como ```SPIFFS```?

&emsp; Con un sistema SPIFFS podemos acceder a la memoria FLASH de la ESP32 (comunicándonos via SPI), lo cual puede ser muy util en caso de que queramos leer, escribir, crear o eliminar archivos con el propósito que busquemos. Hay gran cantidad de posibilidades para crear programas que usen SPIFFS, por ejemplo, podemos crear archivos de configuraciones que usen JSON para almacenar sus datos (contraseñas), podemos guardar datos permanentemente o bien, podríamos guardar archivos HTML o CSS para servicios web (actúa como servidor web).

3. Captura de la extensión ```ESP32 Sketch Data upload``` instalada en Arduino IDE V1

<p align="center">
<img width="700" alt="Screen Shot 2023-03-16 at 14 51 20" src="https://user-images.githubusercontent.com/78717389/225749836-10699f0b-ea58-458e-92be-9d70e8de10b0.png">
</p>

4. ¿Por qué no podemos instalar Sketch Data Upload en Arduino IDE V2?

&emsp; La razón es que el IDE 2.0 de Arduino no está construido en Java, por lo que no se pueden usar los plugins diseñados para el IDE 1. 

5. Captura de las lecturas de los sensores imprimiéndose en el monitor serie con formato json, usando el programa ```json_serializer```

<p align="center">
<img width="700" alt="Screen Shot 2023-03-16 at 16 12 47" src="https://user-images.githubusercontent.com/78717389/225764278-b7ebdced-9e5e-445d-af35-96b6a27d26b6.png">
</p>

6. Push con el programa ```json_serializer```, el cual serialice las lecturas de los sensores en formato json y los imprima en el monitor serie.

<p align="center">
<img width="700" alt="Screen Shot 2023-03-16 at 16 16 58" src="https://user-images.githubusercontent.com/78717389/225764838-58010c24-6258-4ab4-92a3-90e211edc3eb.png">
</p>

# Módulo RF 

1. Video en donde se vea que el celular envíe y reciba caracteres desde y hacia el ESP, usando el programa de ejemplo de Bluetooth que usamos en clase. Se tiene que ver simultáneamente el uso de la app "Terminal Bluetooth" y el monitor serial de Arduino.

<p align="center">

https://user-images.githubusercontent.com/78717389/226054648-ca2dfba1-1d4b-4c1d-9d2a-4f9701c2b135.mp4

</p>

2. Captura de pantalla de la recepción de lecturas de los sensores en la Terminal Bluetooth del celular.

<p align="center">
<img width="150" alt="Screen Shot 2023-03-16 at 16 16 58" src="https://user-images.githubusercontent.com/78717389/226056482-c9a5ead5-a1bd-44ca-8c92-d97ab3ecad1c.jpeg">
</p>

3. Captura de la conexión al WiFi local con ESP32. Debe mostrarse el SSID y la IP asignada al ESP.

<p align="center">
<img width="700" alt="Screen Shot 2023-03-17 at 16 42 47" src="https://user-images.githubusercontent.com/78717389/226069579-1923fa10-d3c9-4067-9432-e29721fc77fc.png">
</p>

4. Captura de la prueba de Ping al ESP32 desde la terminal de la PC.

<p align="center">
<img width="700" alt="Screen Shot 2023-03-17 at 17 29 57" src="https://user-images.githubusercontent.com/78717389/226069590-e7f8a880-fa57-48cd-b974-55d0d30f1e1d.png">
</p>

5. Captura del archivo ```Credentials.h```.

<p align="center">
<img width="700" alt="Screen Shot 2023-03-17 at 17 30 57" src="https://user-images.githubusercontent.com/78717389/226069602-162a2ad2-5204-4a03-ad9c-3aa1bc9d401c.png">
</p>

6. Responder: ¿Podemos usar simultáneamente WiFi y Bluetooth con ESP32?

Técnicamente no, ya que ESP32 sólo un módulo RF de 2.4 GHz, el cual se comparte con Bluetooth (BT & BLE) y Wi-Fi. Por lo que no se pueden recibir y transmitir datos vía Bluetooth y Wi-Fi al mismo tiempo (y viceversa). Lo que se puede hacer es alternar muy rápidamente entre ambos métodos, simulando (de manera limitada) dos módulos independientes.

7. Responder: ¿Por qué creamos Credentials.h?

Principalmente para no hardcodear las passwords en el programa principal. Es preferible tener nuestras claves dentro de un archivo .h aparte, mejor aún encriptadas.

8. Push con los programas ```Bluetooth_logger``` y ```Conexion_WiFi```. 

<p align="center">
<img width="700" alt="Screen Shot 2023-03-17 at 17 45 50" src="https://user-images.githubusercontent.com/78717389/226070440-fb747b8e-3c2b-45cf-8c18-da632b901788.png">
</p>

