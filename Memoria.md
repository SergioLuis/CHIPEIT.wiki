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
