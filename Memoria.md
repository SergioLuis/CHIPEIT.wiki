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
