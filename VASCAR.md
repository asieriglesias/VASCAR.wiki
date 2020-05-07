# Contenidos:
## Introducción	
## Requerimientos	
## Especificaciones	
### Hardware del Proyecto	
### Esquema por Bloques	
### Fuente de Alimentación	
### Microcontrolador	
### Interfaces de Comunicación	
### Software	
## Desarrollo	
### Diseños FreeCad	
### Carro	
### Soporte de Batería	
### Soporte de QR	
### Caja de Led	
### Diseños Proteus	
### Sensores	
### Control de batería	
### Indicadores Led	
### Materiales	
### Motores	
### Pantalla táctil	
### Controladores de velocidad	
### Reguladores de tensión	
### Raspberry Pi	
### Arduino	
## Puesta a punto	
## Futuras mejoras	
## Conclusiones	
## Referencias	


# Introducción

Este proyecto a sido desarrollado por alumnos de Mantenimiento Electrónico de Don Bosco. La idea es crear una plataforma customizable y autónoma para poder cumplir diversas funciones. 

El proyecto consiste de un carro metálico el cual hemos automatizado para que mediante una página web podamos enviarlo a diferentes puntos. Estos puntos serán códigos QR ubicados al lado de una línea negra la cual seguirá el carro. Los códigos los leerá usando un lector de códigos QR ubicado en la parte de abajo y esta información pasará a una Raspberry la cual comparará el valor de la lectura con la página web utilizando un programa de python y, si ambos valores coinciden, mandará una señal a un Arduino que parará los motores del carro. El carro se moverá usando unos motores de Hoverboard alimentados por una batería de 36 V y seguirá una línea negra ubicada en el suelo utilizando unos sensores infrarrojos.

En este apartado explicaremos detalladamente las diferentes partes que forman este proyecto y las especificaciones de dichas partes.

## Hardware del Proyecto

### 1. Esquema por Bloques

![Arduino](https://github.com/asieriglesias/VASCAR/blob/master/Imagenes/Bloques.png)

### 2. Fuente de Alimentación

Para alimentar este proyecto, hemos utilizado una batería de 36V y 4000mA. Hemos elegido esta batería ya que los motores se alimentan a 36V y con 4000mA la batería durará suficiente como para que este proyecto sea útil. Para poder alimentar los controladores (Max 36V), hemos usado un regulador de tensión LM2596 ya que la batería al máximo de carga tiene 42V y de esta forma nos ahorraremos posibles fallos.

Además de esta batería, hemos usado una segunda batería de 7.4V y 3600mA para alimentar la Raspberry. Hemos utilizado otro regulador en esta parte para bajar esta tensión a 5V y evitar fallos por exceso de tensión.

### 3. Interfaces de Comunicación

En este proyecto contamos con diferentes partes que se comunican entre sí y, para ello, hemos usado diversas tecnologías. Para la comunicación entre la Raspberry y el servidor API, hemos usado una conexión wifi mediante la cual la Raspberry se conecta a internet y accede al servidor. La comunicación entre Raspberry y Arduino se realiza mediante una conexión serie por USB. Por esta conexión se pasará la orden de parada que envía la Raspberry al Arduino cuando el carro tiene que detenerse y se alimenta el Arduino. Además del Arduino, la Raspberry tiene conectados otros dos USB: uno es el lector de códigos QR encargado de detectar la posición de parada del carro y otro es de la pantalla que permite usar la función táctil de la misma. Por último, la pantalla se conecta a la Raspberry usando un cable HDMI para poder visualizar la interfaz de la misma.

## Software

### * Python 

Python es un software de programación centrado en que el código sea fácil de leer. Es una herramienta fácil de usar y de aprender pero permite realizar programas complejos. En este proyecto, lo hemos usado para hacer el programa que llevará la raspberry y que se encargará de controlar el lector de QR.

### * Trello

Trello es una herramienta que utiliza el método canvas para gestión de proyectos online. Esta nos permitirá organizar rutinas de trabajo, priorizar tareas, generar avisos y muchas otras opciones. La aplicación es un tablero muy intuitivo el cual se distribuye en columnas o listas fijas personalizadas, donde reflejaremos las distintas fases de cada tarea en nuestro proyecto. Estas estarán subdivididas en entradas o tarjetas, las cuales harán referencia a cada una de las tareas o labores del proyecto.

### * Arduino

Este software nos permite poder configurar nuestro controlador ATMega , de nuestra placa de arduino. 
Este software utiliza un lenguaje de programación basado en C++.

### * Github 

Este software es una página web donde nos permite subir diferentes tipo de archivo creando un usuario. 

### * Proteus

Con este programa podremos crear los diferentes circuitos que necesitamos y podremos simularlos en ello, de esta forma podremos comprobar de antemano que posibles fallos nos pueden aparecer, además de un apartado donde podemos crear un archivo LPKF que nos permite generar nuestro circuito en PCB. 

### * FreeCad

Mediante este programa conseguiremos hacer los diseños 3D para los soportes del carro junto a su diseño.


