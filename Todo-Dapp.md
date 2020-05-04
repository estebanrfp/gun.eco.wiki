Vamos a construir una aplicación P2P! Este tutorial asume que tienes una experiencia moderada de desarrollo web (no? Mira nuestra [Guía para principiantes](./Learn-Code)!), y te guiará a través de cada paso.

Comencemos con un poco de HTML básico, para crear una aplicación de lista de tareas públicas multiusuario:

```html
::: {codepen: 'link', tab1: 'codemirror'} :::
::: {editor: 'main'} :::
::: {startblock: '1'} :::
<html>
  <body>
    <h1>Todo</h1>

    <form id="sign">
      <input id="alias" placeholder="username">
      <input id="pass" type="password" placeholder="passphrase">
      <input id="in" type="submit" value="sign in">
      <input id="up" type="button" value="sign up">
    </form>

    <ul></ul>

    <form id="said">
        <input id="say">
        <input id="speak" type="submit" value="speak">
    </form>

::: {endblock: '1'} :::
::: {startblock: '2'} :::
  </body>
</html>
::: {endblock: '2'} :::
```

 > Este editor de código es interactivo! Cámbielo y actualiza la aplicación en vivo.

Primero, necesitamos incluir [GUN](https://gun.eco/), [SEA](https://gun.eco/docs/SEA), y el adaptador WebRTC justo encima del cierre de la etiqueta`</body>`! (Más algunos jQuery, pero podrías usar React/Vue/etc.)

```html
    <script src="https://cdn.jsdelivr.net/npm/gun/examples/jquery.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/gun/gun.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/gun/sea.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/gun/lib/webrtc.js"></script>
    <script>
    // dApp code will go here!
    </script>
```

(Agregue este código al editor interactivo anterior!)

### Pero los CDN son peligrosos!

Por motivos de seguridad, le recomendamos que incluya estas dependencias con su aplicación, en lugar de confiar en una CDN pública. (¡Aunque amamos jsDelivr! ¡Es gratis, de código abierto y nos da estadísticas de descarga!)

> Consejo: si todas tus dependencias son locales, tu aplicación puede funcionar offline-first! entonces GUN se sincronizará cuando vuelva a estar en línea.

### Qué sucede con require, import, etc.?

Qué sucede con `require` y minificado bundles? Yupe, puede hacerlo también! Solo sigue las [instrucciones](./Installation). Por simplicidad y accesibilidad, este artículo usa el most-common-denominator de herramientas. Cualquier desarrollador con experiencia avanzada debería poder seguir fácilmente y cambiar de forma independiente las etiquetas de script simple a la sintaxis ES6. Sin embargo, cualquier desarrollador que no entienda cómo funcionan las etiquetas de script debe volver a aprender los conceptos básicos.

### Que es RTC, SEA, etc.?

GUN es una base de datos gráfica. SEA es una biblioteca [criptográfica](https://gun.eco/explainers/data/security.html) para GUN, y WebRTC permite conexiones P2P a otros navegadores. GUN está diseñado para ser modular y tiene muchas capas. Para una vista de alto nivel del ecosistema, mira el archivo principal[léame](https://github.com/amark/gun). Pero aprenderemos más sobre estas cosas en los próximos pasos.

::: {nextstepcompare: 'start'} :::
```
::: {startblock: '3'} :::
::: {insertblock: '1'} :::
    <script src="https://cdn.jsdelivr.net/npm/gun/examples/jquery.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/gun/gun.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/gun/sea.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/gun/lib/webrtc.js"></script>
    <script>
::: {endblock: '3'} :::
    // dApp code will go here!
::: {startblock: '4'} :::
    </script>
::: {insertblock: '2'} :::
::: {endblock: '4'} :::
```
::: {nextstepcompare: 'end'} :::

::: {step: 'Peers'} :::

```html
::: {codepen: 'link', tab1: 'codemirror'} :::
::: {editor: 'main'} :::
::: {insertblock: '3'} :::
/* replace this line */
::: {insertblock: '4'} :::
```

Lo primero que queremos hacer es inicializar GUN y conectarnos con otros pares en una red. Para comenzar, conectemos a 2 pares, uno en su red local (que le mostraremos cómo configurarlo más adelante) y uno en una red pública. Agregue esta línea a la aplicación, reemplazando el comentario:

```javascript
    var gun = Gun(['http://localhost:8765/gun', 'https://gunjs.herokuapp.com/gun']);
```

### ¿No son esos servidores? ¡Pensé que GUN era P2P!

Los navegadores (y los cortafuegos de Internet) e incluso WebRTC, por razones de seguridad heredadas, no le permitirán conectarse directamente a otras máquinas a menos que tengan una dirección IP accesible públicamente (¡su 'localhost' podría! Si tiene una dirección IPv6 y no tiene cortafuegos) . Para evitar esto, WebRTC usa "servidores de señalización" públicos para coordinar dónde están los pares que no son IPv6 (como un navegador), y ** luego ** intenta establecer una conexión P2P si es posible.

Entonces, para responder la pregunta, sí: GUN es P2P pero Internet no, está roto y estamos trabajando para solucionarlo con [AXE](http://axe.eco/).

### ¿Cómo se descubren los pares?

GUN mejora las cosas a través de "pares de retransmisión". Ejecutan automáticamente un "servidor de señalización" dentro de ellos, pero también se pueden descentralizar por completo. No tienen una lógica centralizada, e incluso si sus pares no pueden establecer una conexión WebRTC, pueden usar un [DAM](./DAM) (Daisy-chain Ad-hoc Mesh-network) algoritmo de red para transmitir mensajes entre pares que no están directamente conectados. Son fáciles de ejecutar, no requieren mantenimiento y se pueden implementar en 1 clic:

[![Deploy](https://www.herokucdn.com/deploy/button.svg)](https://heroku.com/deploy?template=https://github.com/amark/gun)

> Nota: ¡Pronto, se formarán en un DHT automático con AXE! Si no desea que su par aparezca en la lista, deberá deshabilitar la función DHT.
 
También puede ejecutar uno en su máquina local, lo cual es excelente para fines de desarrollo, directamente desde la terminal: (consulte el [LÉAME] (https://github.com/amark/gun) si tiene algún problema con el comando, o para otras formas de implementar pares de retransmisión, como Docker, Now, etc.)
$`npm install gun && cd node_modules/gun && npm start`

O aquí hay un **crazy 1-liner** para ejecutar un nodo igual: (Sin embargo, no le recomendamos que haga esto, consulte el [Ejemplo de HTTP para una mejor referencia de documentación](https://github.com/amark/gun/blob/master/examples/http.js).)

```javascript
gun = (Gun = require('gun'))({web: require('http').createServer(Gun.serve(__dirname)).listen(8765) })
```

### ¿Dónde se almacenan los datos?

A diferencia de Bitcoin, que tiene que almacenar todos los datos en todos los pares, GUN puede hacer que cualquier compañero almacene cualquier (o todos) datos. Lo que realmente almacenan generalmente se decide según a qué datos está suscrito el par (lo veremos en las siguientes secciones). Sin embargo, los pares de retransmisión intentarán optar por el modo de "par de retransmisión" y almacenar todo (si pueden).

En los navegadores, los datos se almacenarán en `localStorage` de forma predeterminada, pero también existe un adaptador` indexedDB` utilizando RAD (nuestro motor de almacenamiento Radix).

En el nodo, RAD volcará por defecto en el disco con `fs`, pero los complementos para AWS S3 y otros sistemas de almacenamiento también están disponibles.

::: {nextstepcompare: 'start'} :::
```
::: {startblock: '5'} :::
::: {insertblock: '3'} :::
    var gun = Gun(['http://localhost:8765/gun', 'https://gunjs.herokuapp.com/gun']);
::: {endblock: '5'} :::
::: {insertblock: '4'} :::
```
::: {nextstepcompare: 'end'} :::

::: {step: 'Users'} :::

```html
::: {codepen: 'link', tab1: 'codemirror'} :::
::: {editor: 'main'} :::
::: {insertblock: '5'} :::
/* Add code here... */
::: {insertblock: '4'} :::
```

Es importante tener en cuenta que *la topología de pares* (a qué máquinas está conectado en una red) no tiene nada que ver con *la seguridad del usuario o de los datos*. Puede que estés conectado con Alice y Bob, pero estarás sincronizando datos sobre Carl y Dave de una manera perfectamente segura. Como tal, GUN tiene un [User](./User) sistema construido sobre las primitivas criptográficas de [SEA](./SEA).

Ahora necesitamos agregar algún código para manejar el registro de usuario y el inicio de sesión:

```javascript
::: {startblock: '6'} :::
    var user = gun.user();

    $('#up').on('click', function(e){
      user.create($('#alias').val(), $('#pass').val());
    });

    $('#sign').on('submit', function(e){
      e.preventDefault();
      user.auth($('#alias').val(), $('#pass').val());
    });
::: {endblock: '6'} :::
```

> Nota: También deberá hacer clic en "iniciar sesión" después de hacer clic en "registrarse", ya que no se inicia sesión automáticamente.

Como apropiadamente nombrado, instanciamos un `user` [chain](./Functional-Reactive-Programming) fuera de `gun`, y usar ese contexto de cadena para realizar más operaciones relacionadas con el usuario. Como registrar un nuevo usuario con `.create` o iniciar sesión con `.auth` pasándole los valores de entrada del formulario HTML a través de jQuery (o cualquier framework de UI que elija).

### Pero los nombres de usuario y las contraseñas no son únicos ni seguros!

Correcto. Así que tenga cuidado, **los nombres de usuario no son únicos** en SEA (sin embargo, los inicios de sesión seguirán funcionando), y SEA **no** genera claves basadas en contraseñas. Para obtener más información sobre cómo funciona esto, consulte la serie de explicadores animados [Criptografía de dibujos animados](https://gun.eco/explainers/data/security.html) animadas de 1 minuto.

### ¿Qué sucede si un usuario olvida su contraseña?

Contraseñas [se puede restablecer](./FAQ#how-can-i-change-a-user-password) (sin un servidor), pero necesita una UI/UX alrededor - antes de agregar eso, sí, Si su usuario olvida su contraseña, su cuenta no podrá recuperarse. Así que **ten cuidado**, ¡y prepárate para esto temprano! Una solución óptima para las redes sociales (no bancarias) sería hacer una recuperación de "amigo" de 3 factores.

### ¿No es peligroso que las contraseñas y las claves estén en JS?

Sí, si no tiene cuidado, XSS u otros ataques podrían robar la contraseña de su usuario (o peor aún, sus claves privadas). ¡Así que **tenga cuidado**, y aliente a los usuarios a usar [MetaMask](https://metamask.io/) con los complementos de SEA! Esto mantendrá contraseñas y claves en el navegador, no en la aplicación.

::: {nextstepcompare: 'start'} :::
```
::: {startblock: '7'} :::
::: {insertblock: '5'} :::
::: {insertblock: '6'} :::
::: {endblock: '7'} :::
::: {insertblock: '4'} :::
```
::: {nextstepcompare: 'end'} :::

::: {step: 'App'} :::

```html
::: {codepen: 'link', tab1: 'codemirror'} :::
::: {editor: 'main'} :::
::: {insertblock: '7'} :::
/* 1 */

/* 2 */

/* 3 */
::: {insertblock: '4'} :::
```

¡Ahora por fin podemos construir la lógica de todo! Hay 3 cosas que queremos lograr:

1. Cuando el usuario agrega un elemento, guárdelo y sincronícelo con GUN.
2. Actualiza la interfaz de usuario.
3. Cambie la interfaz de usuario al cerrar sesión o en la aplicación.

En primer lugar, debemos manejar el envío del formulario del artículo. Reemplazar `/* 1 */` con este:

```javascript
::: {startblock: '8'} :::
    $('#said').on('submit', function(e){
      e.preventDefault();
      if(!user.is){ return }
      user.get('said').set($('#say').val());
      $('#say').val("");
    });
::: {endblock: '8'} :::
```

`user.is` será falso si el usuario no ha iniciado sesión. Puede usar esto para luego redirigir a los usuarios a una pantalla de inicio de sesión.

Si hemos iniciado sesión, entonces `user.get('said').set(data)` agrega un elemento a una tabla dentro del `'said'` documento en el gráfico `user`. ¡Yupe, GUN puede manejar fácilmente modelos múltiples, clave/valor y todo! Consulte el [Curso intensivo](./Crash-Course) para obtener más ejemplos.

Ahora, queremos que estos elementos se muestren realmente en la interfaz de usuario. Entonces pegue este jQuery juice en `/* 2 */`:

```javascript
::: {startblock: '9'} :::
    function UI(say, id){
      var li = $('#' + id).get(0) || $('<li>').attr('id', id).appendTo('ul');
      $(li).text(say);
    };
::: {endblock: '9'} :::
```

Si quieres saber cómo funciona, lee nuestro HTML/JS [Guía para principiantes](./Learn-Code).

Finalmente, agregue esto en lugar de `/* 3 */`, esto manejará el evento de inicio de sesión:

```javascript
::: {startblock: '10'} :::
    gun.on('auth', function(){
      $('#sign').hide();
      user.get('said').map().once(UI);
    });
::: {endblock: '10'} :::
```

[SEA](./SEA) llama al evento `'auth' cuando el usuario inicia sesión con éxito. Esto se puede usar para activar un cambio de UI, como ocultar el formulario de inicio de sesión.
> Nota: ¡Agregue una función **recordarme**, para permanecer conectado automáticamente, con `user.recall ({sessionStorage: true})`!

`user.get('said').map().once(UI)` es en realidad uno de los comandos más complejos en GUN, incluso si parece simple. Realiza una búsqueda gráfica entre pares en la red, de la siguiente manera:

 - Recorre la propiedad `'said' desde el nodo `user` como punto de partida en un gráfico
 - Como lo que el usuario dijo es en realidad una tabla de elementos, querremos tomar cada elemento en él con [`.map`](./API#map).
 - Map es un método de transmisión que puede transformar, filtrar, reducir, etc. datos, o simplemente "obtener cada elemento" si no se proporciona ninguna función.
 - [`.once`](./API#once) se llama con cada elemento *once*, en contraste con [`.on`](./API#on) que se llama muchas veces con actualizaciones en tiempo real.
 - Cuando se agregan elementos a la tabla en el futuro, `.map` seguirá disparando un `.once` con el nuevo elemento.

¡Y eso es todo! La función UI se encargará de agregarlo al HTML al enviar el formulario. Pero aún más genial, también lo sincronizará automáticamente en tiempo real con otros pares en la red usando el dApp. ¡Sin embargo, nadie puede editar sus artículos a menos que inicien sesión con el mismo nombre de usuario y contraseña! Todo es criptográficamente seguro e incluso funciona. offline-first.

¡Todo en aproximadamente 50 líneas de HTML y JS! En la siguiente sección, implementaremos su dApp para realizar pruebas.

::: {nextstepcompare: 'start'} :::
```
::: {startblock: '11'} :::
::: {insertblock: '7'} :::

::: {insertblock: '8'} :::

::: {insertblock: '9'} :::

::: {insertblock: '10'} :::
::: {endblock: '11'} :::
::: {insertblock: '4'} :::
```
::: {nextstepcompare: 'end'} :::

::: {step: 'Deploy'} :::

```html
::: {codepen: 'link', tab1: 'codemirror'} :::
::: {editor: 'main'} :::
::: {insertblock: '11'} :::
::: {insertblock: '4'} :::
```

En realidad, ¡no hay nada que desplegar! ¡Su dApp debería funcionar igual si la usa aquí, la guarda como un archivo HTML local, la aloja en páginas de GitHub o un CDN, o la implementa con su par de retransmisión en Heroku u otra nube!

En aras de la simplicidad, "implementemos" copiándolo en CodePen usando el botón "Editar en Codepen" en la parte superior derecha del editor. Una vez que se cargue en CodePen, haga clic en "guardar" (como anónimo) allí, ahora tendrá una URL para compartir con su dApp, ¡envíela a mamá, Bob o a mí!

Luego, intente iniciar sesión tanto en *esta* vista previa como en la vista previa de CodePen con `testing` como nombre de usuario y `testing123` como contraseña. **¡Deja una reseña de este tutorial como un elemento en la lista de tareas pendientes**! ¡Y debería ver que dApps carga y sincroniza los comentarios de las personas!

Si algo ya no funciona, significa que probablemente alguien haya tirado la cuenta a la basura (no lo haga) y puede ser imposible iniciar sesión (verifique si hay errores en la consola). Si nota que esto sucede, **por favor [cuéntenos en la sala de chat](https://gitter.im/amark/gun)** para que podamos solucionarlo.

¡Ahora **usted** puede usar esto como una plantilla para construir el dApp de sus sueños! O echa un vistazo [D.Tube](http://D.Tube) y [notabug.io](http://notabug.io), P2P alternativas a YouTube y Reddit, ambos construidos con GUN. ¡Definitivamente saluda en la sala de chat y cuéntanos lo que estás construyendo!

 ~ fin!

### Pero espere, ¿qué pasa si quiero artículos privados, tengo permisos o tengo una ACL?

¡Yupe, eso también es posible! Agregaremos un método [`user`](./User) para ello, pero por ahora necesitará usar [SEA](./SEA) directamente. Aquí hay una [video demo](https://youtu.be/ZiELAFqNSLQ) trabajando en acción, 1: 1 o incluso en [groups](https://gun.eco/explainers/data/private.html) !

### ¿Cómo puedo buscar a otros usuarios o encontrar cosas?

No es seguro usar nombres de usuario como enlaces, en su lugar querrá usar las claves públicas del usuario como su nombre de cuenta único. Al igual que `gun.user()` le da el contexto para su usuario conectado, hacer `gun.user(pubKey)` le dará un contexto de cadena para ese usuario.

Mejor aún, nuestro sistema [Identifi](https://github.com/identifi/identifi-lib) le permite buscar y verificar nombres de usuario, o indexar casi cualquier cosa, ¡construido por el segundo desarrollador de Bitcoin, Martti Malmi!

### ¿Funciona para aplicaciones colaborativas, donde varios usuarios editan el mismo objeto?

¡Si! Incluso cosas como en tiempo real [videojuegos P2P WebVR multijugador](https://twitter.com/marknadal/status/962013903004684288)!

### ¿Cómo pagan mis usuarios por las cosas?

Tendrá que usar Bitcoin o esperar [AXE](http://axe.eco).

### Other questions?

 - ¿Necesitas ayuda? habla con nosotros: https://gitter.im/amark/gun .
 - API preguntas? http://stackoverflow.com/questions/tagged/gun ?
 - Encontrado un error? Informar en: https://github.com/amark/gun/issues ;