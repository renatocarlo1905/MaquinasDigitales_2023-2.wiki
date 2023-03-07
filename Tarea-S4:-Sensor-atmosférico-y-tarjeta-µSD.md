# Sensor atmosférico

1. El ejemplo ```wire_scan``` es un programa de arduino que obtiene las direcciones que se comunican con el bus I2C de un periférico conectado a nuestra computadora:

<br>
<div align="center">
   <img width="700" alt="Wire_scan" src="https://user-images.githubusercontent.com/78717389/222645499-1c153b5a-5cd6-4154-9220-c1cec704a0d9.png">
</div>
<br>

2. El sketch ```sensor_atmosferico``` arroja lecturas de temperatura y presión en formato ```(Presión,Temperatura)```. Los datos se almacenan en la variable payload, que se construye con la función ```sprintf```: 

<br>
 

<br>
<div align="center">
   <img width="700" alt="Sensor_atm" src="https://user-images.githubusercontent.com/78717389/222646545-526c4341-bd4b-4aec-a64f-83e526b721a6.png">
<br>
<img width="700" alt="Sensor_atm_plotter" src="https://user-images.githubusercontent.com/78717389/222646775-2d827863-8bd8-4d03-ab4d-4843d3162f73.png">
</div>
<br>

3. Push del sketch ```sensor_atmosferico```.
 
<div align="center">
<img width="700" alt="Screen Shot 2023-03-06 at 8 44 21" src="https://user-images.githubusercontent.com/78717389/223143264-139640bb-5c9b-4aee-af89-bf22ecf13efe.png">
</div>
<br>

# Protocolo SPI e I2C
Conexiones del sensor atmosférico y del lector de tarjetas µSD:

<div align="center">
<img width="700" alt="Conexión sensor atmosférico" src="https://user-images.githubusercontent.com/78717389/223558905-be83f33b-b63b-44e3-89e2-743214b5901c.jpg"> 
<br>

<img width="700" alt="Conexión lector de tarjetas SD" src="https://user-images.githubusercontent.com/78717389/223558928-fc742a51-be3d-4b79-a00d-2e46e6136b13.jpg"> 
</div>
<br>

**¿Por qué es adecuada la decisión de usar el protocolo I2C  para comunicar al sensor atmosférico y el protocolo SPI para comunicar al lector de tarjetas µSD?** 

Principalmente se debe al número de pines del lector de tarjetas uSD y del sensor atmosférico. Para el caso del sensor se requiere el de **reloj** y el de **datos**, mientras que en el lector requiere el chip ```select```, ```MISO```, ```MOSI```y **reloj**. Además, el protocolo ```SPI```es el protocolo que más rápido envía bits, por lo que es más apropiado para el lector donde se requiere mayor velocidad de comunicación. 

# Lector de tarjetas

<div align="center">
<img width="700" alt="Screen Shot 2023-03-07 at 15 30 56" src="https://user-images.githubusercontent.com/78717389/223561586-a994b31d-d3bb-495a-acbd-f3a421384ca3.jpeg"> 
<br>

https://user-images.githubusercontent.com/78717389/223560160-520bcaa3-c860-40df-b797-1ce1dedd132a.mp4 

<img width="700" alt="Screen Shot 2023-03-07 at 15 30 56" src="https://user-images.githubusercontent.com/78717389/223560295-fbbb9a14-aa60-48a2-9ad1-df1a80b62f01.png"> <br>

<img width="700" alt="Screen Shot 2023-03-07 at 16 02 24" src="https://user-images.githubusercontent.com/78717389/223563613-3e077462-3d2d-4bdd-839d-2a90dab5180b.png">


</div>
