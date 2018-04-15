Para esta versión trabajamos con las articulaciones codo y hombro.

## Articulaciones

* **Codo:** Para realizar la medida de esta articulación se utilizó un sensor de proximidad Sharp dispuesto en el antebrazo, la dinámica de esta medida consiste en partir de una distancia inicial máxima que corresponde a la disposición del brazo completamente extendido, a medida que se vaya doblando la articulación, la distancia obtenida por el sensor va disminuyendo, estableciendo así una relación entre la distancia y el ángulo de flexión del brazo.

* **Hombro** Para esta articulación la medida se realizo con un sensor acelerómetro-giróscopo MPU6050 dispuesto en la parte posterior del bicep y determinamos la posición del brazo dependiendo del angulo obtenido con respecto a la posición inicial (Brazo completamente extendido hacia abajo).

<p align="center">
<img width="629" height="182" src="https://github.com/maxeekhout33/Proyectos2_EC3882/blob/master/Brazo.PNG">
</p>
Figura 1: Articulaciones

## Otras Características:

* **Detector de golpes en el dispositivo:** Se utilizó un sensor knock KY-031 para detectar movimientos bruscos en el brazo robótico controlado.

<p align="center">
<img width="314" height="91" src="https://github.com/maxeekhout33/Proyectos2_EC3882/blob/master/knock.PNG">
</p>
Figura 2: Detector de golpes

* **Inhabilitador de movimiento del brazo:** Para esta característica se empleó un sensor de Efecto Hall en la punta de un dedo y un imán en otro de manera de que cuando se acercasen estos indicara que se inhabilitara el movimiento de la extremidad manipulada.

<p align="center">
<img width="151" height="151" src="https://github.com/maxeekhout33/Proyectos2_EC3882/blob/master/efecto_hall.PNG">
</p>
Figura 3: Inhabilitador de movimientos