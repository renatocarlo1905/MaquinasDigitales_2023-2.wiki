# PWM
1. **Video en el que se controle el brillo del LED con el potenciómetro.**

<p align="center">
https://user-images.githubusercontent.com/78717389/236367231-c5b7ff0e-be13-4601-aac8-01d957dcef08.mp4
</p>

2. **Video en el que se controle el brillo del LED con el fotoresistor.**

<p align="center">
https://user-images.githubusercontent.com/78717389/236367238-d7aaa13d-6c8c-4498-bb03-e5448c34ba02.mp4
</p>

3. **Emitir una señal PWM suena complejo. ¿Por qué simplemente no variamos el voltaje de entrada de un LED para controlar su brillo?
Explicar los siguientes conceptos y señalarlos en un esquema: 1) Ciclo de trabajo 2) Frecuencia de PWM.
Hace unas semanas utilizamos la función ```analogRead()```, la cual convierte las señales analógicas en digitales. Responder: ¿Por qué ```analogWrite()``` no hace la operación inversa de ```analogRead()``` y en su lugar emite una señal PWM? ¿Cuál es la función opuesta a analogRead(), es decir, la que ocupa el DAC del microcontrolador para emitir señales analógicas? Apóyate en la documentación de Arduino y ESP32 Arduino core.**

En general variar el voltaje de entrada de un LED puede funcionar para algunos casos, pero tiene limitaciones en cuanto a la precisión y la eficiencia. En cambio, utilizar una señal PWM permite controlar el brillo de un LED de manera más precisa y eficiente, al enviar pulsos de voltaje a una frecuencia constante y variar el ciclo de trabajo de dichos pulsos. 
<br>
1. El ciclo de trabajo se refiere al porcentaje de tiempo que la señal PWM está en un estado alto (encendido) en cada ciclo de la señal. Por ejemplo, un ciclo de trabajo del 50% significa que la señal PWM está encendida la mitad del tiempo y apagada la otra mitad del tiempo.
2. La frecuencia de PWM se refiere a la cantidad de ciclos de la señal que ocurren por segundo. Una frecuencia más alta significa que los pulsos se emiten más rápidamente, lo que puede permitir un control más preciso del brillo.
<br>

**¿Por qué ```analogWrite()``` no hace la operación inversa de ```analogRead()``` y en su lugar emite una señal PWM?**

Pues bien, la función ```analogWrite()``` emite una señal PWM en lugar de convertir una señal analógica porque los microcontroladores tienen limitaciones en cuanto a la cantidad de pines que pueden utilizarse como salidas analógicas. En cambio, utilizando PWM se puede emular una señal analógica a través de una salida digital.
<br>

**¿Cuál es la función opuesta a analogRead(), es decir, la que ocupa el DAC del microcontrolador para emitir señales analógicas?**

La función opuesta a ```analogRead()``` en Arduino es la función ```analogWrite()```. Esta función utiliza el DAC (Convertidor Analógico a Digital) del microcontrolador para emitir señales analógicas en lugar de convertir señales analógicas en digitales.

4. **(Opcional) ¿Cuál es la frecuencia de la señal PWM que emite ```analogWrite()```?¿Ves alguna potencial desventaja en que ```analogWrite()``` no tenga una opción para modificar la frecuencia de PWM o la resolución del ciclo de trabajo?**

En el caso del ESP32, la frecuencia de la señal PWM emitida por la función ```analogWrite()``` depende del pin utilizado y de la configuración del registro correspondiente al temporizador en el que se basa la señal PWM. La frecuencia por default en los pines GPIO de salida en el ESP32 es de 1 kHz, pero se puede ajustar mediante la modificación de los registros correspondientes. Además, la resolución del ciclo de trabajo en el ESP32 es de 8 bits, lo que permite ajustes más precisos en comparación con los 10 bits de resolución de la señal PWM en la placa Arduino UNO.

Una posible desventaja de que ```analogWrite()``` no tenga una opción para modificar la frecuencia de PWM o la resolución del ciclo de trabajo es que en algunos casos específicos, como el control de ciertos tipos de motores o el uso de ciertos dispositivos electrónicos, puede ser necesario ajustar estas características para obtener un mejor rendimiento o precisión.


5. **Push con el programa "led_pwm"**

<p align="center">
<img width="700" alt="Screenshot 2023-05-04 at 23 01 26" src="https://user-images.githubusercontent.com/78717389/236380760-06206d5c-279a-49a0-9ae7-a6872b3d966e.png">
</p>

# Timestream

1. **Captura de la tabla ```Axolote_Carlo``` en Timestream.**

<p align="center">
<img width="700" alt="Screenshot 2023-05-04 at 19 09 44" src="https://user-images.githubusercontent.com/78717389/236359766-c51bed68-d90d-42db-8396-3c8b5dc7b9e4.png">
</p>

2. **Captura de la regla de redireccionamiento  de mensajes MQTT ```Axolote_Carlo``` en la consola de administración de AWS.**

<p align="center">
<img width="700" alt="Screenshot 2023-05-04 at 19 13 01" src="https://user-images.githubusercontent.com/78717389/236359991-7f15ee0d-d4e4-4aa8-bf1a-7e14df14aca1.png">
<img width="700" alt="Screenshot 2023-05-04 at 19 19 52" src="https://user-images.githubusercontent.com/78717389/236360487-18c23040-e76d-4a90-988b-c56e0ce6d278.png">
</p>

3. **Explicar la función de los elementos de las declaraciones SQL: 1) ```SELECT``` 2)```FROM``` y 3) ```WHERE```.**

```SELECT``` se utiliza para seleccionar los campos o columnas de una tabla, ```FROM``` indica de qué tabla se van a seleccionar los datos y ```WHERE``` se utiliza para filtrar los resultados de una consulta según una o varias condiciones.

4. **¿Qué función tiene el "Rol" que se asocia a la regla de redireccionamiento?**

Se utiliza para conceder permisos específicos a los recursos que interactúan con Timestream. Por ejemplo, crear una regla de redireccionamiento en Timestream, es necesario asociar un rol IAM (Identity and Access Management) que tenga permisos para escribir en la tabla de destino o en otro servicio de almacenamiento. 

5. **Previsualización de los datos meteorológicos en tu tabla de Timestream.**

<p align="center">
<img width="700" alt="Screenshot 2023-05-04 at 20 28 48" src="https://user-images.githubusercontent.com/78717389/236366165-dd0d7436-1ca7-40c6-b686-36ccf9267db5.png">
</p>

6. **Explicar brevemente qué es Timestream y menciona dos características que la distingan de otras bases de datos. ¿Para qué otros aplicaciones se sugiere?**


Timestream es un servicio de base de datos en la nube que permite almacenar, procesar y analizar grandes volúmenes de datos de series temporales de manera escalable y eficiente. Se podría decir que sus principales distinciones de otra base de datos es su escalabilidad y facilidad de uso ya que está diseñado para escalar automáticamente en función del volumen de datos de series temporales que se ingresan, además de tener una interfaz de usuario sencilla y una API intuitiva que facilita la carga, el procesamiento y la consulta de datos de series temporales (batch, semi real time y real time). 


7. **Captura que pruebe que ya tienes una cuenta en Grafana.**

<p align="center">
<img width="700" alt="Screenshot 2023-05-04 at 20 26 09" src="https://user-images.githubusercontent.com/78717389/236365911-9a7317cd-8629-47ae-8e34-f1f05aa18869.png">
</p>