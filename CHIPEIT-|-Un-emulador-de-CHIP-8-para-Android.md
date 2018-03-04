El quién, el porqué y el cómo de un emulador de CHIP-8 para Android, en el contexto de la asignatura Tecnologías Multimedia e Interacción, impartida durante el curso 2017/2018 en el Máster de Ingeniería Informática de la Universidad Complutense de Madrid.

## Participantes

Componentes del grupo 6:
* [Enrique Ugedo Egido](https://github.com/ugedo)
* [Jhonny Vargas Paredes](https://github.com/jhvargas3112)
* [Mikel Cazorla Pérez](https://github.com/mikelcaz)
* [Sergio Luis Para](https://github.com/SergioLuis)

## Motivación del proyecto

Uno de las mayores hitos evolutivos para la civilización del Planeta Azul es, sin duda, la construcción de las primeras máquinas universales para el procesamiento de la información: ingenios imponentes de gran tonelaje construidos a partir de válvulas de vacío, diódos de cristal, relés, resistores y capacitores.

Pensadas para realizar cálculos con una rapidez y precisión más allá de la capacidad del ser humano, las secuencias de cálculos correctamente ordenadas podían resolver una infinidad de desafíos. Lo más asombroso de estas máquinas era su inagotable potencial para ser reprogramadas, pudiendo no solo transformarse para _computar_ nuevos problemas, sino también, con suficiente tiempo y memoria, emular cualquier otra en su interior [[1](https://en.wikipedia.org/wiki/Turing_machine_equivalents)].

Casi al mismo tiempo que fue posible construirlas, la humanidad comenzó a pensar en como utilizarlas con un propósito igualmente relacionado con los seres evolucionados que habitan el Planeta Azul: jugar.

Desde aquel mítico tres en raya programado por Alexander Shafto Douglas en 1952 [[2](http://thecartridge.net/articulo/cual-fue-realmente-el-primer-videojuego)] hasta -por poner un ejemplo de proyecto innovador- Nintendo Labo [[3](https://www.youtube.com/watch?v=P3Bd3HUMkyU)], la industria ha cambiado mucho. La imaginación sigue siendo la misma, pero los medios técnicos de antaño hacen a los videojuegos clásicos casos de estudio muy interesantes en cuanto a la interacción se refiere, por ser -como Labo-, pioneros en un terreno inexplorado.

¿Cómo manejaban esos videojuegos los comandos del jugador? ¿Cómo dibujaban en la pantalla gráficos? ¿Y el sonido? No disponemos del hardware de la época para estudiarlo de primera mano, pero **podemos recrear su funcionamiento mediante software**.

CHIP-8 es un lenguaje de programación interpretado. Fue diseñado, a mediados de los años 70 [[4](https://en.wikipedia.org/wiki/CHIP-8)] [[5](https://archive.org/details/byte-magazine-1978-12)], para que programar y portar videojuegos entre plataformas fuese una tarea más sencilla, en los tiempos en los que cada máquina era un mundo. Desde entonces, ha saltado a cada plataforma hardware y software existente, incluidas algunas tan exóticas como Half-Life 2 [[6](https://www.geek.com/games/chip-8-emulator-running-in-half-life-2-1294979/)] (sí, un emulador de videojuegos programado con el motor de otro videojuego). El dicho podría ser:

> Si calienta silicio, emula CHIP-8.

![Publicación original en Byte Magazine](http://blog.scottlogic.com/ceberhardt/assets/chip8/byte-magazine.jpg)

Mediante el intérprete para Android podremos revivir _ports_ de videojuegos tales como Pong, Space Invaders o PacMan, algunos de ellos programados hace más de treinta años, en el bolsillo de cualquier nostálgico.

## Descripción

El presente proyecto consiste en un emulador de CHIP-8 para el sistema operativo móvil Android, que permita ejecutar software programado para la plataforma original, de forma que juegos escritos hace más de treinta años puedan ser ejecutados en dispositivos fabricados hoy día.

## Funcionalidades

La funcionalidad básica del emulador es ser capaz de ejecutar software programado para la plataforma original. Por supuesto, se añaden pequeñas funcionalidades _nice to have_:

* Gestión de ROMs:
    * Carga de ROMs desde el sistema de ficheros de Android.
    * Listado de las ROMs abiertas recientemente.
* Guardado y cargado de _snapshots_:
    * Posibilidad de pausar el juego y volver más tarde a él, aun cuando la aplicación haya sido cerrada o el móvil reiniciado.
* Capturas de pantalla del juego.
    * Con la posibilidad de guardarlas o compartirlas.

## Requisitos técnicos

En un videojuego la interacción se articula, normalmente, en tres ejes:

* Lo que el jugador **ve**.
* Lo que el jugador **escucha**.
* Lo que el jugador **toca**.

Será necesario pues conocer la plataforma en la que se está desarrollando el emulador para conseguir una experiencia satisfactoria en estos tres medios.

* **Manejo de los comandos del jugador** a través de una pantalla táctil.
    * Android provee de mecanismos, mediante su framework de interfaz de usuario, para la creación de métodos de entrada sencillos y eficaces.
* **Manejo manual del dibujado por pantalla**:
    * Para mostrar los gráficos del videojuego, será necesario realizar un dibujado en pantalla completamente controlado, interpretando para ello el contenido en crudo de las direcciones de memoria reservadas a dicho propósito.
* **Reproducción de sonido**:
    * Los videojuegos programados en CHIP-8 pueden utilizar las capacidades sonoras del dispositivo donde se ejecutan, por lo que esto será necesario también aquí.

El _targetSdkVersion_ de la aplicación será **Android 4.4 KitKat**. Con los datos de cuota de mercado [[7](https://developer.android.com/about/dashboards/index.html)] liberados a enero de 2018, con esto se cubrirían el 94,3% de los dispositivos con Android.

El lenguaje de programación escogido es Kotlin. Es una apuesta por el futuro del lenguaje en el ecosistema de la plataforma, con el objetivo de que el emulador perdure en el tiempo. Y, en caso de encontrar alguna restricción impuesta por el propio lenguaje, siendo este completamente interoperable con Java, este último puede llegar a donde el primero no lo haga.

## Referencias

[1] "Turing machine equivalents", Wikipedia, 2018. [Online]. Disponible: https://en.wikipedia.org/wiki/Turing_machine_equivalents. [Accedido: 03-Mar-2018].

[2] A. Guevara, "¿Cuál fue realmente el primer videojuego?", Thecartridge.net, 2018. [Online]. Disponible: http://thecartridge.net/articulo/cual-fue-realmente-el-primer-videojuego. [Accedido: 03-Mar-2018].

[3] "First Look at Nintendo Labo", YouTube, 2018. [Online]. Disponible: https://www.youtube.com/watch?v=P3Bd3HUMkyU. [Accedido: 03-Mar-2018].

[4] "CHIP-8", Wikipedia, 2018. [Online]. Disponible: https://en.wikipedia.org/wiki/CHIP-8. [Accedido: 03- Mar- 2018].

[5] "An Easy Programming System", Byte magazine, vol., pp. 108-122, 1978. [Online]. Disponible: https://archive.org/details/byte-magazine-1978-12 [Accedido: 03-Mar-2018].

[6] "CHIP-8 emulator running in Half-Life 2", Geek.com. [Online]. Disponible: https://www.geek.com/games/chip-8-emulator-running-in-half-life-2-1294979/. [Accedido: 03-Mar-2018].

[7] "Paneles de control", Android Developers. [Online]. Disponible: https://developer.android.com [Accedido: 04-Mar-2018].