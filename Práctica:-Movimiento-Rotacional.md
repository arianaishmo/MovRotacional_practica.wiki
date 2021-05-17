# Práctica 3: Movimiento Rotacional

## Objetivo:
* Implementar en una plataforma de desarrollo de videojuegos (game engine) algunas de las
ecuaciones de la cinemática del movimiento rotacional en 2D.

## Procedimiento:

* Para esta práctica se utilizó Godot Engine para la implementación de un movimiento rotacional respecto al tiempo dada por la ecuación 
> _θ(t) = −1 −0.6*t + 0.25*t^2_

1. Se montó la escena con un _sprite_ de una ruleta y dos etiquetas con deslizador para no saturar demasiado la escena cuando se desplegaran los valores.


![](https://github.com/arianaishmo/MovRotacional_practica/blob/main/img/sprites.PNG)



2. En el  código se inicializaron las variables
* _r_ es una variable booleana que será nuestra bandera para detener la ruleta en el segundo que deseemos.
* _t_ es en la que acumularemos el tiempo en segundos.
* _rotate_ es en la que se irán cambiando los valores de tetha con respecto al tiempo


![](https://github.com/arianaishmo/MovRotacional_practica/blob/main/img/inicia.PNG)


3. En el cuerpo del código se encuentra la ecuación como tal y se puede ver como actúa en el video de muestra de la ejecución.


![](https://github.com/arianaishmo/MovRotacional_practica/blob/main/img/cuerpo.PNG)


Esta ecuación hace que se inicie girando a la izquierda y luego a la derecha como se muestra en el cambio de signo de los valores de tetha.


![](https://github.com/arianaishmo/MovRotacional_practica/blob/main/img/tetha.PNG)
