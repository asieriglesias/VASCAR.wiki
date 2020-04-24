# Desarrollo

## Diseños FreeCad 

A lo largo del proyecto hemos tenido que diseñar varias piezas para diferentes funciones, en este apartado se explicaran sus usos y las medidas que hemos utilizado. 

### Carro

Para la creación del proyecto tuvimos que hacer nuestro propio diseño del carro, para que posteriormente sería soldado en el departamento de soldadura. 

Las medidas que utilizamos fueron adaptadas desde un carro que vimos en internet donde cada plancha es de 500 x 400 mm, el carro tiene una altura 980 mm y los tubos tienen un diámetro de 40 mm 

![Arduino](https://github.com/asieriglesias/VASCAR/blob/master/Imagenes/Carro.png)

### Soporte de Batería 

Para poder sujetar la batería  a la plataforma tuvimos que hacerle un soporte que se pudiera atornillar  a la placa de metacrilato, para ello hicimos agujeros compatibles con tornillos de cabeza plana de 2 mm de radio, por otra parte tiene una altura de 2 mm para que no se moviera, y tiene unas dimensiones de 134 x 75 mm.

![Arduino](https://github.com/asieriglesias/VASCAR/blob/master/Imagenes/Soporte%20Bater%C3%ADa.png)

### Soporte de QR 

Una vez que empezamos a montar todo el carro vimos que necesitábamos  un soporte donde poder sujetar el lector QR. Para ello intentamos hacer un tipo de caja donde introduciremos el QR.

![Arduino](https://github.com/asieriglesias/VASCAR/blob/master/Imagenes/Soporte%20QR.png)

### Caja de Led

Por último hicimos una caja para introducir la placa de los led dentro. De esta forma solo se verán los led, el diseño será enganchado mediante bridas al carro.

![Arduino](https://github.com/asieriglesias/VASCAR/blob/master/Imagenes/Caja%20Leds.png)

## Diseños Proteus

Durante la creación del carro hicimos un total de tres PCBs: para los sensores,  el control de batería y el circuito de LEDs.

### Sensores 

La primera PCB se basa en sensores QTR y su función era detectar la línea. Hicimos dos versiones de esta placa. La primera fue una placa con dos sensores separados por 60 mm ya que nuestra línea es de 50 mm. Después de probar este diseño, concluimos que no tenía la suficiente precisión y por ello hicimos la segunda versión, esta vez con cuatro sensores. Estos sensores están separados los unos de los otros por 15 mm y gracias a esto y unos cambios en el programa conseguimos una precisión bastante mejor.
![Arduino](https://github.com/asieriglesias/VASCAR/blob/master/Imagenes/Sensores.png)

### Control de batería 

La siguiente PCB es un divisor de tensión que nos permite saber el nivel de voltaje de la batería. Con este circuito, obtenemos una tensión de salida equivalente a la tensión de la batería, es decir, cuando la batería está al 100% tendremos 5V de salida y según baje, esta tensión será equivalente.
![Arduino](https://github.com/asieriglesias/VASCAR/blob/master/Imagenes/Control%20Bater%C3%ADa.png)

### Indicadores Led 

La última PCB son una serie de LEDs conectados al arduino, estos indican diferentes situaciones en las que se puede encontrar el carro, encendiéndose el blanco cuando no hay ningún tipo de problema, el azul cuando este se sale de la línea y el rojo cuando la batería cae de cierto punto.

![Arduino](https://github.com/asieriglesias/VASCAR/blob/master/Imagenes/LEDs.png)
