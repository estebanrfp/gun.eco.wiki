Forget, omitir, no sincronizar, etc. esta es una nueva regla aplicada por GUN + SEA en `>=0.2020.421`:

 > Nota: Extremadamente alfa. La propuesta de extensión de protocolo del candidato puede descartarse o no incluirse de manera predeterminada en los pares de SEA si falla como experimento.

Inténtalo tú mismo:

1. Ejecute el par local, abra 2 navegadores.
2. `gun.get('room-name<?60').set("Mark Nadal")`
3. `gun.get('room-name<?60').map().once(console.log)`

Experimentar con:

 - Esto le dice a SEA que codifique 60 segundos (1 minuto) de vencimiento de los registros. (Establezca el límite que desea, pero no se puede cambiar más adelante a menos que sea un objeto nuevo, un alma nueva con un límite diferente).

 - Modo Hyper: ¡combínalo con [tablas hash de contenido] (./Content-Addressing)! `gun.get('room#name<?86400').get(hash).put(data)`, nadie puede editar, solo puede agregar, indexa y olvida después de 1 día.

- Nota: ** los datos aún pueden almacenarse en el disco **, pero impide que se sincronicen con otros pares, podemos tratar con el disco más adelante.

Ahora, después de 1 minuto+ intente recargar, y verá map().once No desencadenar valores antiguos! Diviértete jugando con él, EXTREMADAMENTE ALFA, ¡por favor reporta errores!

Esperemos que esto pueda super cargar características de colaboración más avanzadas/complejas:

 - Bandejas de entrada de usuario (solo en línea)
 - Coordinación de metadatos para enhebrar convos/grupos
 - Generando conexiones WebRTC de 1 apagado u otros fallbacks, etc.
 - Indización más rápida, tenga siempre resultados recientes como búsqueda en Google, listados de AirBnB, etc.
 - Innumerables posibilidades más alucinantes.

Q&A

¿La caducidad solo funciona en el nivel superior? ¿O podemos usarlo en Iris para crear mensajes especiales que caduquen? ¿O incluso usarlo como una configuración de canal como "todos los mensajes caducan después de 7 días"? Podría ser bueno como un recurso de seguridad hasta que tengamos ratchet keys.

 - Todo en GUN está al más alto nivel. Simplemente vincúlelo como un subobjeto si lo desea allí.
 - Esto es a nivel de cable, es de esperar que alguien pueda envolverlo con una buena API en la parte superior para que los desarrolladores no tengan que escribir símbolos de protocolo.
 - Usted especifica cualquier vencimiento en unidades de 1 segundo, pero para un alma, no puede cambiarla, aunque un contenedor en la parte superior podría "cambiar" al generar nuevas tablas según sea necesario y administrar el contexto.
 - Expiry is relative to HAM, no peer is forced to agree on what time it is, altho gun/nts.js will try to sync peer's time and find consensus (interesting easter eggs on this in the white paper), so don't assume expiry = security or true deletes. As it stands, I'm guessing RAD will store within-expiry records, but then has no way (yet) to garbage collect them later, data is probably still on disk & could certainly always be on other peers.

- La caducidad es relativa a HAM, ningún par está obligado a acordar qué hora es, aunque gun/nts.js intentará sincronizar el tiempo de su par y encontrar un consenso (interesantes huevos de pascua sobre esto en el libro blanco), así que no asuma vencimiento = seguridad o eliminaciones verdaderas. Tal como está, supongo que RAD almacenará registros dentro del vencimiento, pero luego no tiene forma (todavía) de recolectarlos más tarde, los datos probablemente todavía estén en el disco y ciertamente siempre podrían estar en otros pares.