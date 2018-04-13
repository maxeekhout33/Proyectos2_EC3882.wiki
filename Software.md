En esta sección se explica los procesos de recepción y envío de datos en el microprocesador, así como el protocolo de comunicación utilizado y el desarrollo de la interfaz gráfica del proyecto.

## Recepción y envió de datos en el microprcesador DemoQE:
Para realizar esta labor, se implementó un maquina de Estados formada por 3 funciones principales, Esperar, Medir y Enviar, el valor de bandera que se utiliza para transitar de un estado a otro se altera mediante una interrupción por tiempo.

* Esperar: Es un estado intermedio en el cual se está apenas iniciado el programa o luego de haber pasado por el estado Medir y Enviar previamente. Una vez ocurrido el llamado de interrupción por tiempo, El sistema pasa a la rutina de manejo de este donde cambia el valor de bandera Estado de Esperar a Medir. Mientras que no ocurra esta interrupción el sistema se mantiene en el estado Esperar.

* Medir: Su principal función es adquirir los datos presentes en los puertos de entrada y guardarlo en las variables detallados en la tabla 1:

| Puerto de entrada del DemoQe | Componente del DemoQE asociado | Variable asociada en el código |    Sensor   |
|:----------------------------:|:------------------------------:|:------------------------------:|:-----------:|
|             PTA0             |           Canal 0 ADC          |              iADC1             |    Sharp    |
|             PTA1             |        Rx puerto Serial        |              iADC2             |  Giroscopio |
|             PTA6             |             Bit5:IO            |               D1               |    Knock    |
|             PTA7             |             Bit4:I0            |               D2               | Efecto Hall |

Tabla 1: Puertos de entrada y variables correspondientes.
