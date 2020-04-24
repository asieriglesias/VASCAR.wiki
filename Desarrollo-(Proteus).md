## Diseños Proteus

Durante la creación del carro hicimos un total de tres PCBs: para los sensores,  el control de batería y el circuito de LEDs.

### Sensores 

La primera PCB se basa en sensores QTR y su función era detectar la línea, hicimos esta placa un total de dos veces, la primera contenía solo 2 sensores QTR, mientras que la segunda contiene 4 para tener mayor precisión.

### Control de batería 

La siguiente PCB es un divisor de tensión que nos permite saber el nivel de voltaje de la batería. Con este circuito, obtenemos una tensión de salida equivalente a la tensión de la batería, es decir, cuando la batería está al 100% tendremos 5V de salida y según baje, esta tensión será equivalente.

### Indicadores Led 

La última PCB son una serie de LEDs conectados al arduino, estos indican diferentes situaciones en las que se puede encontrar el carro, encendiéndose el blanco cuando no hay ningún tipo de problema, el azul cuando este se sale de la línea y el rojo cuando la batería cae de cierto punto.
