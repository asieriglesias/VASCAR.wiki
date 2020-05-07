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

