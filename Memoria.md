# Resumen

Durante tres meses se ha elaborado el “core” de un emulador de CHIP-8 escrito en lenguaje Kotlin, así como su cliente para dispositivos Android. Como resultado se ha obtenido una primera versión funcional.

La realización de este proyecto no ha implicado solamente escribir el código, se le ha dado también importancia al diseño, la documentación, el mantenimiento y la planificación. La organización dentro del grupo ha resultado crucial para cumplir con las fechas y alcanzar los objetivos.

Nota: CHIPEIT es software libre y abierto, según la licencia GPL versión 3.

# Descripción
## Acerca de CHIP-8

CHIP-8 es un lenguaje de programación interpretado desarrollado a mediados de los 70 por Joseph Weisbecker para microcomputadoras de 8 bits, con la intención de facilitar la programación de videojuegos.

Los programas de CHIP-8 se ejecutan en un emulador (en forma de código máquina). El lenguaje en sí no es muy diferente al lenguaje de ensamblado de una máquina real, pero su juego de códigos es reducido (por debajo de cuarenta diferentes) y las operaciones son muy simples. Además los recursos de los que los programas disponen son restringidos tal y como define la especificación, de tal manera que prácticamente cualquier máquina puede ejecutar una implementación del emulador con uno de sus juegos sin despeinarse.

En otras palabras, el lenguaje de programación CHIP-8 define una **computadora ficticia y retro creada específicamente para jugar a videojuegos**.

## Acerca de Kotlin

Kotlin es un lenguaje de programación estáticamente tipado y desarrollado desde 2010 por JetBrains para la JVM. Además de interoperar al 100% con Java, tiene desde el principio soporte para Android, y ha sido respaldado como lenguaje nativo por Google en 2017.

En la práctica, Kotlin demuestra ser un lenguaje conciso que implementa mucho de lo que Effective Java solo puede recomendar, y su diseño hace que a menudo los errores se manifiesten en tiempo de compilación (o con un buen IDE, mucho antes). Algunas de las diferencias a destacar son que de forma predeterminada las variables no pueden valer “null”,  que carece de tipos básicos, que tiene tipos de función y que carece de excepciones “controladas”.

## Acerca de CHIPEIT

CHIPEIT es un emulador que implementa la especificación de CHIP-8. Se divide en dos módulos principales:

Un “core” independiente de plataforma llamado ‘**chipeitlib**’ que implementa las instrucciones, y simula los principales elementos hardware, tales como la CPU, los registros, la memoria o el reloj.
Una aplicación Android basada en _chipeitlib_.
A lo largo del proyecto se ha mantenido el core separado con el fin de que se puedan escribir nuevas implementaciones para diversas plataformas, mientras que en la aplicación los esfuerzos se han centrado en hacerla escalable a la vez que agradable y llamativa para los jugadores, tanto en su funcionamiento como en su estética (de marcado corte retro).
Como proyecto de software libre, además pretende ser útil para otros que tengan interés en aprovechar el código o se puedan beneficiar de los conocimientos adquiridos. Para facilitar este cometido (y el propio desarrollo) se han construido las páginas de la wiki, escritas en inglés en el empeño de comunicarse con el mayor número de personas posible.

# Instrucciones de uso
## Instalación

Para Android 7.0 Nougat y versiones anteriores:
1. Activar la instalación de aplicaciones de “orígenes desconocidos” en Ajustes → Seguridad → Administración de dispositivos
1. Acceder a https://github.com/SergioLuis/CHIPEIT/releases/tag/DEMO-0.1
1. Descargar el APK y abrirlo. Seguir los pasos para su instalación.

Para Android 8.0 Oreo y versiones posteriores:
1. Activar la instalación de aplicaciones desconocidas en Ajustes → Apps y notificaciones → Acceso especial a apps → Instalar apps desconocidas → Chrome/Firefox/WebBrowser… → Permitido
1. Acceder a https://github.com/SergioLuis/CHIPEIT/releases/tag/DEMO-0.1
1. Descargar el APK y abrirlo. Seguir los pasos para su instalación.

## Compilación y construcción

Si fuese necesario, las instrucciones han sido redactadas en la wiki del projecto: [https://github.com/SergioLuis/CHIPEIT/wiki/Building-and-executing](https://github.com/SergioLuis/CHIPEIT/wiki/Building-and-executing)

## Ejecución

Al abrir la aplicación, lo primero que se encuentra el jugador es una lista de _ROMs_ cargadas que corresponden a distintos juegos de CHIP-8 disponibles para ser emulados.

Pulsando sobre uno de los juegos aparecerá un menú con un botón de reproducción y dos “checkboxes” con opciones de ejecución que son necesarias para algunas _ROMs_.

Estas opciones son:
* Enable CPU load/store quirk.
* Enable CPU shift quirk.

Se refieren a _quirks_ (excentricidades) necesarias para el funcionamiento de algunos juegos. El motivo se explica en una sección más adelante.

Dentro del juego, en la parte superior se verá la escena y en la parte inferior de la pantalla aparece un teclado matricial de 4x4 con el que manejar el juego e interactuar con él. Cada _ROM_ tiene asignadas las funciones necesarias para su uso a unas teclas, éstas deberán ser accionadas por el jugador de forma certera para completar la partida.

En cualquier momento se pueden utilizar los controles de la barra de navegación de Android para volver a la ventana anterior o salir de la aplicación. Pulsando la tecla de cambiar de aplicación, o si otra aplicación irrumpe en primer plano, la partida del juego quedará pausada.

# Objetivos

## Objetivos generales

La idea de crear un emulador de CHIP-8 surgió del propósito de **aprender a diseñar e implementar emuladores**, sujeto a las restricciones de tiempo del curso. Bajo la premisa de salir de la zona de confort, se escogió el **lenguaje de programación Kotlin** ya que ninguno de los miembros del grupo lo había usado jamás.

Estos fueron desde el principio los elementos motivadores, y principales objetivos. Aunque puedan parecer abstractos, han quedado reflejados tanto en la wiki como en el repositorio de código.

En primer lugar, porque la aplicación existe más allá de esta memoria. Al ser libre y estar en un repositorio público, puede descargarse y comprobarse su grado de compleción, algo imposible si no se hubiese cumplido con las competencias descritas.

En segundo lugar, porque tras aprender las primeras construcciones del lenguaje y comenzar a crear código propio, de cuando en cuando surgía una necesidad particular, ocurría algún comportamiento inesperado, o se producía una discusión cuyas conclusiones acababan documentadas en la sección de [convenciones de código](https://github.com/SergioLuis/CHIPEIT/wiki/Contributing#coding-conventions) de la wiki. También prueba que el estilo evolucionó durante el proceso.

En tercer lugar, porque con las sucesivas iteraciones se mejoró poco a poco la arquitectura del programa. La historia de las ramas puede atestiguar esos cambios, lo que sirve de indicador de las mejoras de los procesos mentales. La virtud de completar un emulador desde cero reside en proporcionar una visión de conjunto de su funcionamiento.

## Objetivos de CHIPEIT

El primer objetivo era lograr **reproducir las “ROMs”** (o _imágenes_), que contienen código máquina para la plataforma CHIP-8. Esto requería algo más que emular los componentes internos: también proporcionar a los jugadores unos medios de interacción.

Los jugadores pueden _ver_ a través de una pantalla de 64 por 32 píxeles.
Los jugadores pueden _escuchar_ un zumbador capaz de emitir un único tono.
Los jugadores pueden _tocar_ el juego gracias a un teclado matricial de 4x4.

Es de suponer que el dispositivo que ejecuta el emulador no tenga en realidad ni uno solo de esos elementos, así que el segundo objetivo era crear la **implementación del cliente para Android**, que tiene un doble propósito.

Primero, el “core” está aislado de los detalles de cada plataforma, de modo que debe comunicarse (y completarse) con el cliente para acceder a sus recursos. Además, disponer de un cliente era necesario para poder probar su correcto funcionamiento.

Segundo, el cliente convierte al emulador en una aplicación estándar de Android con sus comodidades y modismos, lo que permite a los jugadores (y a los desarrolladores) interactuar con el emulador de la manera que conocen y les resulta intuitiva.

# Logros

El principal logro ha sido conseguir un emulador funcional de CHIP-8 para Android, que promete horas de diversión.

El proyecto ha sido documentado profusamente a través de la wiki, y gracias al sistema de control de versiones ha quedado huella del trabajo realizado, permitiendo a la comunidad disfrutarlo y aprender de él. Se le ha dado importancia a este aspecto bajo el convencimiento de que es fundamental para que CHIPEIT prospere más allá de la primera versión hacer que trabajar en él sea tan fácil y productivo como sea posible.

Se ha implementado una versión preliminar de la interfaz de usuario, y hay diseños de la versión definitiva que dan soporte a las características “deseables” previstas que no han sido incluidas por el momento.

Otra mejora efectuada con respecto a los objetivos iniciales fue la reproducción fidedigna del comportamiento del teclado del COSMAC VIP, una de las computadoras donde funcionaba originalmente CHIP-8 y creada también por Joseph Weisbecker.

Además, el proyecto se ha logrado gestionar de forma eficiente gracias a una férrea metodología de grupo y al reparto de tareas. Es destacable en este sentido que el desarrollo del “core” de emulación se ha efectuado “a ciegas”,  ya que la aplicación se empezó a construir después.

Si bien era de esperar que no funcionase al primer intento, la corrección de errores llevó tan solo unas horas, que incluyeron la inoportuna necesidad de implementar las _quirks_, inicialmente no previstas, pero que permiten a las “ROMs” que siguen la especificación de forma laxa funcionar en CHIPEIT.

Esto significa que incluso con problemas e imprevistos, el mayor riesgo percibido (el de desviarse demasiado del correcto diseño) se superó con rapidez precisamente porque se redujo el margen de errores potenciales.

# Metodología de trabajo

Para la planificación del proyecto se han empleado metodologías ágiles, lo que ha resultado ser un acierto dadas sus características y el tiempo disponible, porque se ha evitado desde el principio convertirlo en una “tienda de caramelos” y sobrecargar al equipo con demasiadas características, y se ha puesto el esfuerzo en hacer que lo que se implemente se pueda documentar, mantener y reutilizar.

La estructura del proyecto está claramente jerarquizada, los builds corren a cargo de Gradle, y se ha empleado Travis CI para automatizar los “builds”. Esta última elección no ha resultado tan útil como se pretendía (sobre todo por fallos del servicio al lanzar las máquinas virtuales), por lo que se considera cambiar de sistema de integración continua en el futuro, pero la automatización en sí resulta imprescindible.

Gracias a una versión adaptada de Git Flow, los “issues” y las tareas a repartir se convirtieron en ramas del repositorio, que luego debían integrarse mediante “pull requests”, no sin antes pasar los test unitarios en el CI, y tras una revisión de un miembro del grupo que no hubiese trabajado en la rama.

Como garantía, las ramas están protegidas y no pueden mezclarse directamente, así que es obligatorio pasar por el proceso. Los resultados pueden verse en las reviews, bastante exhaustivas y extensas, y que han resultado ser una forma eficaz de cazar errores.

A su vez, los diferentes componentes del software eran acompañados de suites de test escritos con ayuda del framework Mockito. El tiempo de desarrollo de los test ha sido extenso, pero ha resultado imprescindible para depurar, y a partir de cierto punto se decidió desarrollar los componentes bajo BDD (“Desarrollo Dirigido por Comportamiento”).

Aunque el trabajo era distribuído entre los miembros del grupo, normalmente por parejas, el equipo entero participaba en las decisiones de cada tarea, y se fomentaba el debate sobre ciertos aspectos de diseño y del lenguaje. Esto revertía en nuevas directrices de estilo, comentarios sobre la especificación y otras cuestiones en forma de páginas de la wiki.
Gracias a esto, se estableció un marco de trabajo común, en el que ante la duda podía consultarse como se había decidido proceder hojeando las notas que se habían tomado y publicado.

Se hizo énfasis en el diseño, y no solo de la arquitectura del programa, sino también de las interfaces y la experiencia de usuario, para lo que se realizaron “mocks” y esquemas que se discutieron e iteraron empleando extensivamente las herramientas que Github proporciona en su sección de issues.

# Dificultades encontradas

Como ya se ha explicado, el “core” de emulación se ha efectuado “a ciegas”, sin poder comprobar el funcionamiento de cada instrucción por separado más allá de los test unitarios. Mientras que estos eran todos superados, al cargar las “_ROMs_” en el emulador resultaba que algunas no arrancaban, otras no dibujaban nada en pantalla, y las que lo hacían mostraban un comportamiento errático o no respondían al teclado.

Depurar un emulador tiene una dificultad característica y es que los síntomas aparecen al ejecutar otro código, escrito en ensamblador, hace años y cuya documentación puede ser difícil de localizar o inexistente.

La solución pasa por una combinación de realizar “logging” de las instrucciones para depurar la ejecución paso a paso, ralentizar la frecuencia del reloj y desensamblar la “_ROM_” original.

Lo primero genera una enorme cantidad de líneas de “log”, ya que el emulador está pensado para ejecutarse a muchos ciclos por segundo y debe acotarse de alguna forma, lo segundo permite visualizar mejor algunos comportamientos que divergen del correcto funcionamiento, y lo tercero indica cual es el comportamiento correcto y da pistas sobre cuál puede ser el error.

Finalmente y gracias a un exhaustivo trabajo de observación y revisión del código, se encontraron dos pequeños errores que causaban los comportamientos erráticos.

Por un lado, la operación “`call`” no incrementaba correctamente el contador de programa, produciendo un bucle de llamadas a sí misma. Por otro lado, en la operación “`drw`”, encargada de dibujar los _Sprites_, estaba realizando una comprobación `OR` en la que uno de los argumentos era el resultado de ejecución de otro método, el segundo, por lo que, en caso de cumplirse la condición en el primer argumento, la evaluación no comprobaba el valor del segundo y ese método no se ejecutaba.

## Quirks del procesador

Además de los pequeños fallos comentados, resulta que hay _ROMs_ que no se ajustan a la especificación de CHIP-8. En concreto, existen dos peculiaridades, que pueden darse de forma simultánea.
* Load/Store: Con este _quirk_ deshabilitado, el registro `I` avanza tantas direcciones como se hayan leído/escrito.
* Shift: Con este _quirk_ habilitado, las operaciones a nivel de bit se hacen `[x <- x]`, si está deshabilitado se hacen `[x <- y]`

## Imprecisiones de la especificación

La documentación seguida para la implementación del set de instrucciones del emulador incurre en algunas imprecisiones.

Es el caso de las instrucciones de desplazamiento de bits. Como ejemplo, el siguiente extracto de la documentación:

![Set Vx = Vx SHT 1.](https://vota.keto.es/chipeit/imprecision.jpeg)
Como puede observarse, la operación recibe `Vx` y `Vy`, sin embargo, no utiliza la variable `Vy`. Eso es porque una de las referencias a `Vx` es incorrecta, se trata en realidad de `Vy`. Implementando “a ciegas”, es difícil de adivinar en cuál de las dos está la errata.

# Trabajo futuro

Ahora que la funcionalidad principal ha sido terminada, las características de la lista de “deseables” que faltan en el cliente pueden ser implementadas. Estas incluyen:

* Gestión de ROMs en la biblioteca de juegos.
* Importar ROMs sobre la marcha.
* Mejor integración con el sistema y el ciclo de vida de Android.
* Guardado de capturas de pantalla.
* Archivo de partidas guardadas.
* Iluminación del teclado para identificar los controles.
* Mejora de la interfaz de usuario.
* Añadir sonido a las escenas de juego.

Antes de proseguir con características más complejas, está previsto dedicar tiempo a mejorar aún más los test y prevenir riesgos que hasta ahora han sido mantenidos a raya, pero con los que hay que lidiar si la base de código se expande.
También con propósitos de depuración y aprendizaje, se considera incluir en el propio emulador un módulo de depuración y desensamblado, ya que de haber contado con uno integrado muchos de los inconvenientes del “logging” masivo y de la dificultad de hacer corresponder la copia en memoria con las operaciones contenidas en la _ROM_ se hubiesen eliminado.

Por otra parte, aún no se han cerrado todos los “issues”. Destaca la documentación de las APIs con ayuda de KDoc, que aunque estaba prevista en una etapa temprana, inicialmente se planteó en una extensión limitada de código y al final se ha postergado para realizarse con un enfoque más ambicioso y completo. Ahora este punto se ha convertido en prioritario y completará lo que ya se empezó con la wiki.

Cuando se pulan los desperfectos, se actualice la documentación y se termine con la lista de deseables, se pretende implementar el juego de operaciones extendido de Super CHIP.

Al estar el proyecto público en Github se pretende abrir su desarrollo a la comunidad en beneficio de esta y del propio CHIPEIT. Se estudiarán otras maneras de dar a conocer al proyecto y mantenerlo relevante.

# Referencias

### CHIP-8
* [https://en.wikipedia.org/wiki/CHIP-8](https://en.wikipedia.org/wiki/CHIP-8)
* [http://www.cs.columbia.edu/~sedwards/classes/2016/4840-spring/designs/Chip8.pdf](http://www.cs.columbia.edu/~sedwards/classes/2016/4840-spring/designs/Chip8.pdf)
* [http://devernay.free.fr/hacks/chip8/C8TECH10.HTM](http://devernay.free.fr/hacks/chip8/C8TECH10.HTM)

### Teclado en COSMAC VIP
* [http://laurencescotford.co.uk/?p=347](http://laurencescotford.co.uk/?p=347)

### Kotlin
* [https://en.wikipedia.org/wiki/Kotlin_(programming_language)](https://en.wikipedia.org/wiki/Kotlin_(programming_language))
* [https://kotlinlang.org/docs/reference/comparison-to-java.html](https://kotlinlang.org/docs/reference/comparison-to-java.html)
