Para hacer el desarrollo del juego mas facil y amigable se decidieron implementar funciones basicas que se pueden llamar para hacer un nivel con las mecanicas que se tienen.
Para hacer un nivel se necesita crear un nuevo archivo .js, en este archivo se puede copiar un nivel de los hechos con anterioridad para tener una base.
    
CrearPiso(), con esta funcion se crea una plataforma que se alinea con la linea roja del cuaderno

CrearTimer(), con esta funcion se crea un reloj que cuenta hasta 9, el reloj no esta bien implementado aun

CrearPlay(), con esta funcion se crea el boton de play/reset que permite iniciar el movimiento en el juego

CrearVector(x,y,potencia,angulo), con esta funcion se crea un vector. El vector necesita la posicion en x, y, su
magnitud y el angulo en grados. Se pueden crear varios vectores sin problema alguno, los vectores se colocan sobre el personaje y al presionar Play el personaje recibe el impulso indicado por el vector.



    