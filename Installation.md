GUN se puede usar tanto en navegadores como en servidores. Hemos facilitado la instalación en muchos entornos diferentes.

## Navegador

Hay un par de opciones:

### Etiqueta script

Lo más fácil es agregar GUN a tu HTML:

```html
<script src="https://cdn.jsdelivr.net/npm/gun/gun.js"></script>
<script>
  // your code here
</script>
```

### Require

Suponiendo que está usando algo como **Webpack** or **Browserify**, primero sigue el [npm](#node) install, luego agregue esto a su código de navegador:

```javascript
var Gun = require('gun/gun');
```

### Import

Igual que con `require`, pero usando la última sintaxis de ES6:

```javascript
import Gun from 'gun/gun'
```

> Nota: por ahora, aunque lo importe, GUN todavía está definido y se usa como una variable global.

## Node

Primero necesita instalar GUN con NPM o Yarn a través de la línea de comando:

$`npm install gun` o $`yarn add gun`

> **Note:** Si no tienes [node](http://nodejs.org/) o [npm](https://www.npmjs.com/) instalado, [lee esto](https://docs.npmjs.com/getting-started/installing-node).

Luego agregue esto a su código de servidor:

```javascript
var Gun = require('gun');
```

> Nota: GUN viene con muchos adaptadores NodeJS predeterminados para almacenamiento y redes. Si no quieres esto, entonces `require('gun/gun')` en su lugar.

### Server

Si realmente desea instalar GUN en un servidor, debe pasarle una instancia HTTP:

```javascript
var server = require('http').createServer().listen(8080);
var gun = Gun({web: server});
```

Le recomendamos que consulte el valor predeterminado [HTTP(S) de ejemplo](https://github.com/amark/gun/blob/master/examples/http.js), o de **Express** y **Hapi** los de la misma carpeta.

### Siguiente?

 - Prueba [Hello World](Hello-World).
 - Mira los 2 minutos [Crash Course](Crash-Course)?
 - Aprenda respuestas prácticas a todas sus preguntas en [EL TUTORIAL INTERACTIVO](Todo-Dapp)!

#### Nota para módulos ECMA

En Node 12, si usas el --experimental-modules flag, puedes usar 
Import Gun from './node_modules/gun/lib/server.js'
y eso hará el truco para aquellos de nosotros que queremos usar ESM modules