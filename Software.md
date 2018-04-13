En esta sección se explica los procesos de recepción y envío de datos en el microprocesador, el protocolo de comunicación utilizado, el desarrollo de la interfaz gráfica del proyecto y su implementación. Cabe tener en cuenta que el proyecto se realizó utilizando el programa CodeWarrior V10.6 junto a la herramienta Processor Expert, sin la necesidad de interfaces extra o interconexiones con software alterno y bajo el Lenguaje de programación C para el DemoQE y Python para la programación de la interfaz gráfica en el Ordenador.

## Recepción y envió de datos en el microprcesador DemoQE:
Para realizar esta labor, se implementó un maquina de Estados formada por 3 funciones principales, Esperar, Medir y Enviar, el valor de bandera _Estado_ que se utiliza para transitar de un estado a otro, se altera mediante una interrupción por tiempo.

<p align="center">
<img width="700" height="400" src="https://github.com/maxeekhout33/Proyectos2_EC3882/blob/master/maquina%20de%20estados.png">
</p>

* **Esperar:** Es un estado intermedio en el cual se está apenas iniciado el programa o luego de haber pasado por el estado Medir y Enviar previamente. Una vez ocurrido el llamado de interrupción por tiempo, El sistema pasa a la rutina de manejo de este donde cambia el valor de bandera Estado de Esperar a Medir. Mientras que no ocurra esta interrupción el sistema se mantiene en el estado Esperar.

* **Medir:** Su función es adquirir los datos presentes en los puertos de entrada y guardarlo en las variables detallados en la _Tabla 1_ y posterior a esto se cambia el valor de bandera _Estado_ a Enviar.

| Puerto de entrada del DemoQe | Componente del DemoQE asociado | Variable asociada en el código |    Sensor   |
|:----------------------------:|:------------------------------:|:------------------------------:|:-----------:|
|             PTA0             |           Canal 0 ADC          |              iADC1             |    Sharp    |
|             PTA1             |        Rx puerto Serial        |              iADC2             |  Giroscopio |
|             PTA6             |             Bit5:IO            |               D1               |    Knock    |
|             PTA7             |             Bit4:I0            |               D2               | Efecto Hall |

Tabla 1: Puertos de entrada y variables correspondientes en código.

* **Enviar:** En este estado se inserta la data de los canales analógicos y digitales dentro del protocolo de comunicación y la nueva trama se envía mediante comunicación serial al ordenador para su posterior uso.

### Código en _Lenguaje C_ de la maquina de Estados:
` for(;;){
	  switch(estado){
	  
	  case ESPERAR:
		  break;

	  
	  case MEDIR:
	    			CodError = AD1_MeasureChan(TRUE, 0);			//Medida del canal 0 Sharp
	    			CodError = AD1_GetChanValue16(0, &iADC1.u16);
	    			
	    			iADC2.u8[1]=Data_Arduino[0];					//Medida del Giroscopio
	    			iADC2.u8[0]= 0x00;
	    			  
	    			D1 = Bit5_GetVal(); 							//Medida sensor Digital knoc
	    			D2 = Bit4_GetVal(); 							//Medida sensor Digital Efecto Hall
	    			
	    			estado = ENVIAR;
	    			break;
		  
	  case ENVIAR:
		  
		  //Protocolo de Comunicación, En la posición 0 se guarda el encabezado de la trama
		  
		  //Sensores Analógicos
		  dTrama[2] = ((iADC1.u16 >> 4) &(0x7F));	        //Byte 2 y 3 (D1, D2 Y A1) Sharp
		  dTrama[1] = ((iADC1.u16 >> 11)&(0x1F));
		  
		  dTrama[4] = ((iADC2.u16)&(0x7F));			//Byte 3 y 4 (D3, D4 y A2) Giroscopo
		  dTrama[3] = ((iADC2.u16 >> 7)&(0x1F));
		  
		  //Sensores Digitales
		  if(!D1){
			  dTrama[1] = dTrama[1]|(0x40);
		  }
		  if(!D2){
		  			  dTrama[1] = dTrama[1]|(0x20);
		  		  }
		  
		CodError = AS1_SendBlock(dTrama, 5, &Enviados2);
		estado = ESPERAR;
		break;
		
	  default:
		  break;
	  }
  } `

## Comunicación DemoQE-Ordenador:
Se efectuó mediante comunicación serial. Se estableció el siguiente protocolo de comunicación para las tramas enviadas mediante este método:

<p align="center">
<img width="605" height="65" src="https://github.com/maxeekhout33/Proyectos2_EC3882/blob/master/protocolo%20de%20comunicacion.PNG">
</p>

Donde:
* **N:** Número de canales analógicos a utilizar.
* **Ax:** Información del sensor Analógico, se utilizaron 2 (Sharp y el giroscopio).
* **Dx:** Información del sensor Digital, se utilizaron 2. (Knock y Efecto Hall).

### Código en _Lenguaje C_ del _Encoding_ del protocolo de comunicación:

`

//Protocolo de Comunicación, En la posición 0 se guarda el encabezado de la trama
		  
		  //Sensores Analógicos
		  dTrama[2] = ((iADC1.u16 >> 4) &(0x7F));	//Byte 2 y 3 (D1, D2 Y A1) Sharp
		  dTrama[1] = ((iADC1.u16 >> 11)&(0x1F));
		  
		  dTrama[4] = ((iADC2.u16)&(0x7F));			//Byte 3 y 4 (D3, D4 y A2) Giroscopo
		  dTrama[3] = ((iADC2.u16 >> 7)&(0x1F));
		  
		  //Sensores Digitales
		  if(!D1){
			  dTrama[1] = dTrama[1]|(0x40);
		  }
		  if(!D2){
		  			  dTrama[1] = dTrama[1]|(0x20);
		  		  }
`

## Procesamiento en el ordenador e interfaz gráfica:

Primero se realiza la recepción de datos provenientes del DemoQE, para ello se lee e puerto  de entrada de la comunicación serial y se procede a decodificar el protocolo de comunicación de los bloques de bytes recibidos:

### Código en _Python_ del _Dencoding_ del protocolo de comunicación:

`"""Inicio de la recepción de datos y la interfaz gráfica"""
    while True: #Mientras el puerto reciba información

        ch = port.read(5)  # Lee n número de bytes. 5 para nuestro caso

        """ Extracción de datos del protocolo de comunicación """

        p1 = format((ch[1] & 31), '05b')  # Hacemos and con 31 para extraer los 5 bits que nos interesan

        p2 = format((ch[2] & 127), '07b')  # Hacemos and con 127 para extraer los 7 bits que nos interesan

        p3 = format((ch[3] & 31), '05b')  # Hacemos and con 31 para extraer los 5 bits que nos interesan

        p4 = format((ch[4] & 127), '07b')  # Hacemos and con 31 para extraer los 5 bits que nos interesan

        D1 = format((ch[1] & 64), '07b')  # Hacemos and con  para extraer el bit del canal digital que nos interesan

        D2 = format((ch[1] & 32), '07b')  # Hacemos and con  para extraer el bit del canal digital que nos interesan

        mensaje_1 = p1 + p2  # Concatenamos los bits correspondientes al canal analógico 1

        mensaje_2 = p3 + p4  # Concatenamos los bits correspondientes al canal analógico 2

        mensaje_1int = int(mensaje_1, 2) * ( 3 / 4095)  # llevamos el valor medido al valor de voltaje equivalente Sharp

        mensaje_2int = int(mensaje_2, 2);  # Llevamos el valor medido al valor enviado por el Giroscopio

        mensaje_3int = int(D1, 2) * (3 / 64)
        mensaje_4int = int(D2, 2) * (3 / 32)`
