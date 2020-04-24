## Materiales

### Motores 

Los motores que hemos utilizado en este proyecto son unos motores de hoverboard de 36V, estos motores tienen 3 pines de alimentación y 5 de realimentación que van a 5V. Mediante estos pines se generan 2 impulsos diferentes que entran por los pines Ha y Hc donde entre ellos tienen 90º de retardo y el tercer pin Hb va a la par de Ha. 

### Pantalla táctil

La pantalla táctil utilizada en este proyecto es una pantalla de 7 pulgadas LCD. Esta pantalla se conecta a la Raspberry utilizando el puerto display y se alimenta conectandola a los pines GPIO. Tiene una resolución de 800x480 y soporta hasta 10 puntos simultáneos táctiles.

### Controladores de velocidad 	

Mediante estos controladores conseguiremos regular la velocidad de los motores mediante un pin VR que está alimentado a 5V, por otro lado nos permiten controlar la dirección de los motores. 

La placa se alimenta a 36V y se encarga de alimentar los motores, aparte tendrá unos pines que nos permitirán hacer una realimentación a +5V. 

### Reguladores de tensión 	

Los reguladores de tensión que hemos utilizado son los LM2596. Estos reguladores convierten la tensión de entrada en una tensión de salida inferior. Esta tensión se ajusta mediante un potenciómetro integrado en la placa. La tensión de salida de la placa será constante una vez ajustada ya que utilizan transistores en conmutación, lo cual hace que estos reguladores sean muy eficientes (73%). Su datasheet se encuentra en este enlace.  

### Raspberry Pi

La Raspberry que hemos usado en este proyecto es una Raspberry Pi 3 b+. Este modelo es la última versión de la Raspberry Pi 3, cuenta con un procesador de cuatro núcleos 1.4GHz 64 bits, LAN inalámbrico de doble banda y Bluetooth 4.2. Además de esto, cuenta con las siguientes conexiones: cuatro puertos USB, un puerto HDMI, un puerto Ethernet, un puerto Jack, un puerto USB micro B, 40 pines GPIO, un puerto display y un puerto para cámaras.

![Arduino](https://github.com/asieriglesias/VASCAR/blob/master/Imagenes/Raspberry.png)

En este proyecto, la Raspberry será la encargada de conectarse al servidor API para poder saber la localización en la que debe pararse el carro. Para esto, usaremos un programa de Python que se encargará de controlar el lector de códigos QR y comparar su lectura con la del servidor. Cuando la lectura del código QR y el valor cogido del servidor API coincidan, la Raspberry enviará una orden de parada al Arduino mediante una conexión serie.

### Arduino

Arduino es una placa de software y hardware libre el cual nos permite crear una diversidad de proyectos.  La placa que hemos utilizado a sido un Arduino Leonardo, esta placa contiene 20 pines de entrada / salidas digitales (de los cuales 7 se pueden usar como salidas PWM y 12 como entradas analógicas), un oscilador de cristal de 16MHz, una conexión micro USB que nos permite alimentar la placa a +5V, un conector de alimentación jack de +7V -  +12V, 2 pines de Vin y +5V que nos permiten alimentar y proporcionar alimentación,  un encabezado ICSP y un botón de reinicio.

![Arduino](https://github.com/asieriglesias/VASCAR/blob/master/Imagenes/Partes%20Arduino.png)

Por otra parte el Arduino es el encargado de hacer un control sobre la plataforma, para ello ejecutará diferentes funciones dependiendo de su importancia, esto se entenderá mejor mediante el próximo diagrama de flujo. 

![Arduino](https://github.com/asieriglesias/VASCAR/blob/master/Imagenes/Diagrama%20Arduino.png)

Para empezar haremos una lectura del nivel de batería para tener en cuenta cuando hay que cargarla, tras eso el Arduino recogerá los datos que reciba de los sensores que estarán en todo momento leyendo la línea, mediante estos valores el arduino ejecutara su parte de control. 

Esta parte de control dependerá de los valores que recogemos de los sensores, dependiendo en qué caso nos encontremos los motores se ejecutarán con diferente velocidad. 

![Arduino](https://github.com/asieriglesias/VASCAR/blob/master/Imagenes/Tabla%20Arduino.png)

Este funcionamiento se puede ver mediante el siguiente dibujo: 

![Arduino](https://github.com/asieriglesias/VASCAR/blob/master/Imagenes/Linea.png)

Como se puede apreciar en la figura, cuando uno de los dos sensores centrales  detecta que está fuera de la línea, se gira en el sentido contrario, para volver a colocarse en la línea. El giro se efectúa mediante una diferencia de velocidad entre ambas ruedas, y en el caso de que los sensores estén fuera de la línea esa diferencia será mayor.

Por otro lado una vez que el arduino reciba la orden de parada, habremos llegado a la habitación, se pararan todos los sistema y se encenderá un led el cual nos indicará que el sistema está apagado, para volver a ejecutar el programa tendremos que elegir una habitación y pulsar el botón de arranque.

## Esquemas

### Divisor de tensión: 

Este circuito fue diseñado con la intención de medir el voltaje de la batería. La batería tiene un voltaje que varía entre 30 y 42 voltios, por lo que para medir esto hicimos un divisor de tensión que tendría un voltaje de salida equivalente en todo momento, para enviarlo al arduino y que este lo detecta correctamente. El voltaje con la batería completamente llena, sería de 5 voltios y con la batería descargada serían 3.5 voltios.

### Sensores  QTR: 

Los sensores QTR están conformados por un diodo-led y un fototransistor. El led se ilumina y la luz de este rebota en la superficie, la cual dependiendo de la intensidad de éste será detectado en mayor o menor medida por el fototransistor.

Hicimos uso de 4 de estos para tener mayor precisión y control de estos, y los separamos unos de otros con un espacio de 60 milímetros ya que la cinta que guiaría el camino media 50mm.

![Arduino](https://github.com/asieriglesias/VASCAR/blob/master/Imagenes/Esquema%20Sensores.png)



