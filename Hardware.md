## Sensores:
* Sensor de proximidad _Sharp GP2Y0A21_ : Utilizado para determinar la flexión de la articulación del codo, explicado con mayor detalle en la parte de implementación y diseño

<p align="center">
<img width="465" height="158" src="https://github.com/maxeekhout33/Proyectos2_EC3882/blob/master/sensor_sharp.PNG">
</p>
figura 1: Sensor Sharp


* Acelerómetro-giróscopo Mpu6050: Utilizado para determinar la flexión de la articulación del hombro, explicado con mayor detalle en la parte de implementación y diseño

<p align="center">
<img width="470" height="160" src="https://github.com/maxeekhout33/Proyectos2_EC3882/blob/master/sensor_giroscopo.PNG">
</p>
figura 2: Acelerómetro con giróscopo


* Sensor de efecto Hall Hal501: Empleado para generar una señal de alarma que refleje el deseo de inhabilitar el movimiento de la extremidad superior controlada, explicado con mayor detalle en la parte de implementación y diseño.

<p align="center">
<img width="302" height="170" src="https://github.com/maxeekhout33/Proyectos2_EC3882/blob/master/sensor_hall.PNG">
</p>
figura 3: Sensor de efecto Hall


* Sensor knock KY-031: Empleado para generar un señal de alarma que refleje un golpe en la extremidad superior controlada, explicado con mayor detalle en la parte de implementación y diseño.

<p align="center">
<img width="386" height="125" src="https://github.com/maxeekhout33/Proyectos2_EC3882/blob/master/sensor_knock.PNG">
</p>
figura 4: Sensor knock


## Alimentación:

La alimentación del montaje se realiza mediante un regulador portátil que convierte el voltaje AC de linea a alrededor de 6.5V DC, posteriormente, este voltaje se vuelve a limitar con un circuito de alimentación como el se muestra en la figura 4 que lleva estos 6.5V a 5V necesario para el funcionamiento de nuestros sensores.


<p align="center">
<img width="594" height="208" src="https://github.com/maxeekhout33/Proyectos2_EC3882/blob/master/regulador_3.PNG">
</p>
figura 5: Circuito de alimentación

## Canal de adquisición:
Esta etapa se emplea como un acondicionamiento de los valores de salida de los sensores para la recepción y posterior procesamiento en el DemoQE sin comprometer su integridad, estos circuitos poseen las siguientes características:

### Circuito de acondicionamiento para sensores analógicos:

Este canal de acondicionamiento se utilizó para la señal proveniente del sensores infrarrojo Sharp, tomando en cuenta que el voltaje máximo a la salida de este era de alrededor de 3.1V se realizó un divisor de tensión con las resistencias de 15kΩ y 22kΩ, en donde el mayor voltaje obtenido disminuyó a 1.5V.
<p align="center">
<img width="386" height="141" src="https://github.com/maxeekhout33/Proyectos2_EC3882/blob/master/adquisicion_canal_analogico.PNG">
</p>
figura 6: Canal de adquisición para sensores analógicos.

Para la realización de este circuito se utilizó el integrado LM324 en configuración seguidor para aislar el sensor del DemoQE, este integrado presenta las siguientes características:

<p align="center">
<img width="792" height="185" src="https://github.com/maxeekhout33/Proyectos2_EC3882/blob/master/adquisicion_canal_analogico_amplificador.PNG">
</p>
figura 7: Características integrado LM324.

### Circuito de acondicionamiento para sensores digitales:
Para los sensores digitales no se utilizó ningún integrado, solo se hizo un divisor de voltaje con resistencias de 15k y 22k para reducir su voltaje de salida de 5V a alrededor de 3V, a demás se utilizó un zener de 3V como regulador para proteger la integridad del DemoQE garantizando un valor máximo de entrada de 3V.

<p align="center">
<img width="386" height="141" src="https://github.com/maxeekhout33/Proyectos2_EC3882/blob/master/adquisicion_canal_digital.PNG">
</p>
figura 8: Canal de adquisición para sensores digitales.

Cabe resaltar que aunque el giroscopio al tener una medida continua, se acondiciona con este canal, debido a que la salida del arduino está aislada, evitando la necesidad de conectarlo al canal de adquisición analógico.


## Microprocesador: 
Para desarrollar el proyecto utilizamos un procesador HCS08DemoQE para realizar el Firmwire y como auxiliar para la adquisición de datos del sensor MPU6050 utilizamos un Arduino One.

<p align="center">
<img width="386" height="141" src="https://github.com/maxeekhout33/Proyectos2_EC3882/blob/master/micro.PNG">
</p>
figura 9: Microprocesadores DemoQE y Arduino one


| Puerto de entrada del DemoQe | Componente del DemoQE asociado | Variable asociada en el código |    Sensor   |
|:----------------------------:|:------------------------------:|:------------------------------:|:-----------:|
|             PTA0             |           Canal 0 ADC          |              iADC1             |    Sharp    |
|             PTA1             |           Canal 1 ADC          |              iADC2             |  Giroscopio |
|             PTA6             |             Bit5:IO            |               D1               |    Knock    |
|             PTA7             |             Bit4:I0            |               D2               | Efecto Hall |
</p>
Tabla 1: Puertos utilizados del DemoQE para adquisición de datos
