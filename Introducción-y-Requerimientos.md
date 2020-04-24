# Introducción:

### Este proyecto a sido desarrollado por alumnos de Mantenimiento Electrónico de Don Bosco. La idea es crear una plataforma customizable y autónoma para poder cumplir diversas funciones. Como plataforma, en este proyecto usaremos un carro el cual hemos automatizado.

### En este proyecto hemos usado diferentes tecnologías, como son la comunicación mediante internet con la raspberry o traspasar los datos que recibamos en la raspberry mediante comunicación serial al arduino. 

### Para crear este proyecto, hemos automatizado un carro utilizando la tecnología de arduino y raspberry pi. Mediante estas tecnologías, recogeremos los datos que se manden desde la página web y enviaremos el carro al lugar indicado. Además, hemos utilizado motores de hoverboard y unos controladores para el movimiento correcto del carro. 

# Requerimientos:

El proyecto es un carro autónomo el cual se moverá siguiendo una línea negra puesta en el suelo. Para leer esta línea, usaremos unos sensores infrarrojos QTR que irán ubicados en la parte de abajo del carro. Además de la línea, usaremos un lector de códigos QR para poder controlar su parada. Haremos que el carro se pare en el QR adecuado mediante una página web a la cual se conectará. Para hacer esta conexión, usaremos una Raspberry Pi 3 que irá en el carro y también controlará el Arduino. 
El Arduino será el encargado de controlar la velocidad y dirección de los motores, los sensores QTR, un botón que usaremos para poner en marcha el carro y unos LEDs que indicarán los diversos estados en los que se puede encontrar el carro.