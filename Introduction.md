 > **Conozca las respuestas a todas sus preguntas en [EL TUTORIAL INTERACTIVO](Todo-Dapp)**! O leer:

GUN es un sistema de almacenamiento y sincronización de datos pequeño, fácil y rápido que se ejecuta en todas partes que JavaScript lo hace. El objetivo de GUN es permitirle concentrarse en los datos que deben almacenarse, cargarse y compartirse en su aplicación sin preocuparse por los servidores, las llamadas de red, las bases de datos o el seguimiento de cambios fuera de línea o conflictos de concurrencia. Esto te permite crear aplicaciones geniales rápidamente, como:

<div style="position: relative; padding-bottom: 56.25%;"><iframe src="https://www.youtube.com/embed/1ASrmQ-CwX4" frameborder="0" allowfullscreen style="border: 0px; position: absolute; width: 100%; height: 100%;"></iframe></div>

![](https://gun.eco/see/3dvr.gif "Juegos 3D multijugador VR")
[![](https://gun.eco/see/aiml.gif "AI/ML Distribuido")](https://github.com/cstefanache/cstefanache.github.io/blob/master/_posts/2016-08-02-gun-db-artificial-knowledge-sharing.md#gundb)
[![](https://gun.eco/see/gps.gif "Seguimiento GPS en tiempo real")](http://gps.gundb.io/)
[![](https://gun.eco/see/dataviz.gif)](https://github.com/lmangani/gun-scape#gun-scape "Data Viz")
[![](https://gun.eco/see/p2p.gif "P2P dApps")](https://github.com/amark/gun/wiki/Auth)
[![](https://gun.eco/see/iot.gif "IoT sync")](https://github.com/Stefdv/gun-ui-lcd#okay-what-about-gundb-)

## Offline-First

Cuando un par del navegador solicita datos, combinará la respuesta con sus propios datos utilizando un [CRDT](https://github.com/amark/gun/wiki/Conflict-Resolution-with-Guns), luego almacena en caché el resultado. Esto significa que:

 - La próxima vez que el navegador solicite esos datos, la respuesta es instantánea, incluso sin conexión.
 - Los datos se replican en cada navegador que lo solicitó.
 - Si su servidor falla, aún puede recuperar sus datos de los navegadores.

Esto hace que la pérdida de información importante sea casi imposible, ya que todas las copias de los datos tendrían que destruirse antes de que se pierdan.

## Distribuido

GUN está totalmente descentralizado (peer-to-peer o multi-master), lo que significa que los cambios no están controlados por un servidor centralizado. Un servidor puede ser un par más en la red, uno que puede tener recursos más confiables que un navegador. Guarda los datos en una máquina y los sincronizará con otros pares sin necesidad de un protocolo de consenso complejo. Simplemente funciona

---

### Pero como funciona?
*Si se siente perdido en palabras de moda, la siguiente descripción puede darle una idea general sobre lo que está sucediendo.*

La base de datos de gráficos de gun se almacena en todos los pares que participan en la red. La mayoría de los escenarios de distribución de datos en los que uno podría pensar son posibles: todos los pares pueden poseer el gráfico completo, o solo un subconjunto del gráfico completo y pueden poseer datos que no existen en ningún otro nodo (todavía). Se considera que toda la base de datos es la unión de todos los gráficos de pares.

No hay límite teórico para el tamaño total de un gráfico de gun. La cantidad de datos que un par tiene disponible localmente está limitada por las restricciones de memoria del entorno host, como el sistema operativo, el navegador, etc. La cantidad de datos que pueden persistir más allá del proceso de ejecución depende del motor de almacenamiento. En un navegador web, generalmente será de 5 MB de almacenamiento local. Un par de retransmisión con almacenamiento de archivos Radix puede conservar cantidades de datos mucho mayores.

Los pares de relevos son pares de gun dedicados que se ejecutan en NodeJS. Recibirán todos los datos que se transmiten a la red y podrán servirlos a pedido. Los pares normales que se ejecutan en un navegador web no comenzarán a descargar toda la base de datos, sino solo las partes que soliciten. Una aplicación de arma bien diseñada solo descargará datos relevantes, en lugar de agotar el ancho de banda y la RAM de los usuarios. Esto y la poca confiabilidad general de los pares del navegador hacen que sea esencial tener uno o más pares de retransmisión funcionando 24/7 para la operación de la mayoría de los casos de uso del mundo real.



### Siguiente?

 - Seguir [EL TUTORIAL INTERACTIVO](Todo-Dapp)!