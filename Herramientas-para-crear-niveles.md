Para hacer el desarrollo del juego mas facil y amigable se decidieron implementar funciones basicas que se pueden llamar para hacer un nivel con las mecanicas que se tienen.
Para hacer un nivel se necesita crear un nuevo archivo .js, en este archivo se puede copiar un nivel de los hechos con anterioridad para tener una base.
En la primera linea debe haber una variable con un nombre, es nombre es como se llama el nivel, cambielo al nombre que guste.
El resto de los cambios se harian dentro de la funcion "create".

CrearFondo(), colocas el fondo de "hoja de cuaderno"

CrearSalida(x,y), colocas la salida del nivel en las coordenadas x e y.
    
CrearPiso(), con esta funcion se crea una plataforma que se alinea con la linea roja del cuaderno

CrearTimer(), con esta funcion se crea un reloj que cuenta hasta 9, el reloj no esta bien implementado aun

CrearPlay(), con esta funcion se crea el boton de play/reset que permite iniciar el movimiento en el juego

CrearBotonDeNivel(x,y,nivel), crea un boton que al ser presionado te lleva al nivel que se le ponga en el 3er parametro

CrearVector(x,y,potencia,angulo), con esta funcion se crea un vector.
El vector necesita la posicion en x, y, su magnitud y el angulo en grados.
Se pueden crear varios vectores sin problema alguno, los vectores se colocan sobre el personaje y al presionar Play el personaje recibe el impulso indicado por el vector.
Los vectores tienen el "centro" en el centro geometrico del sprite, hice eso para que se pudiera rotar naturalmente.
Devuelve un vector, se puede guardar en una variable para hacerle referencia luego.

CrearCuadroVector(x,y,vector), con esta funcion se crea una caja para controlar un vector previamente creado.
Al arrastrar un "numero magnitud" a la caja, esta cambia el modulo del vector que referencia para que se adecue al valor de dicho numero.
Falta implementar el cambio a el angulo del vector referenciado.
Se deberian poder hacer multiples cajas (no probado).
La variable global declarada en el nivel 1 llamada "listaDeCuadros", sirve para que se detecte en que caja es que se esta soltando el numero.
Cuando se crea una caja, debe hacerse push a esta lista (esto se deberia meter dentro de esta funcion despues)

game.add.sprite(x,y,'salida'), no es una funcion, pero basta con llamar a esto para crear una salida en la posicion
dada, el juego detecta que es una salida dentro de ControlJugador();

posInicXPlayer, a esta variable global se le asigna un numero para que sea en ese punto horizontal en el que siempre "spawnee" el jugador

posInicYPlayer, a esta variable global se le asigna un numero para que sea en ese punto vertical en el que siempre "spawnee" el jugador, en phaser el eje y esta invertido, ojo con eso.

CrearJugador(posInicXPlayer, posInicYPlayer); esta funcion crea un jugador y lo asigna a la variable global "jugador"

game.add.sprite(0, 0, 'fondo') con esto se pone el fondo en el juego

Para crear una plataforma se puede usar esto:

var plataforma = platforms.create(0, game.world.height - 64, 'plataforma');
Recuerden que para crear un objeto tienen que cargar la imagen que va a usar primero en la funcion preload, ahi le dan el nombre 'plataforma' a esa imagen

plataforma.scale.setTo(1, 1);
Si quieren deformar la imagen para que sea mas pequeña o mas grande, pueden cambiar los parametros en esto

plataforma.body.immovable = true;
Para que el piso no sea afectado por la gravedad le agregamos esta propiedad

Una vez terminado el nivel, se debe abrir SeleccionDeNivel.js en donde se cambiara la variable global "niveles" para que tenga el nombre de su .js en la posicion que quieran que este el nivel.

Tambien se debe cambiar el archivo Iniciar_juego.js en donde se debe agregar game.state.add('nombre del archivo', nombre de la variable en la primera linea del archivo de su nivel)

Por ultimo se debe cambiar el Juegofisica.html para que carge su .js esto se hace con:
script src = "nombre de su archivo/nivel.js"    /script
Con esto se deberia poder llegar a su nivel al pasar los niveles que le preceden.


    