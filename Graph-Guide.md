Esta guía explicará lo fácil que es crear datos interconectados con las funciones de gráficos de GUN combinando datos basados ​​en `clave/valor`, *relacional* y **documento**. También será una excelente introducción al uso de casi todos los métodos API de GUN.
First let's instantiate the database:

```javascript
const gun = Gun();
```

Luego, agregaremos algunas personas a nuestra base de datos utilizando un enfoque simple de clave/valor.

```javascript
const alice = gun.get('alice').put({name: 'alice', age: 22});
const bob = gun.get('bob').put({name: 'bob', age: 24});
const carl = gun.get('carl').put({name: 'carl', age: 16});
const dave = gun.get('dave').put({name: 'dave', age: 42});
```

> Nota: Si no se encuentran datos en la clave ('alice', etc.) cuando [`.get`](API#get), gun la creará y actualizará implícitamente en un [`.put`](API#put). Esto es útil y conveniente, pero puede resultar problemático para algunos tipos de aplicaciones. Si desea verificar si los datos no existen, use [`.not`] (API#not) primero.

¿Y si queremos obtener sus datos? Podemos [encadenar] (Cadena) fuera de la referencia directamente o volver a obtenerla:

```javascript
alice.on(node => console.log('Subscribed to Alice!', node));

gun.get('bob').once(node => console.log('Bob!', node));
```

> Nota: GUN es una base de datos [funcional reactiva] (FRP) para la transmisión de datos basados ​​en eventos, hay que amar/odiar las palabras de moda, ¿verdad? Esto significa que [`.on`](API#on) se suscribe a actualizaciones en tiempo real y puede recibir llamadas muchas veces. Mientras tanto, [`.once`](API#once) toma los datos una vez, lo cual es útil para operaciones de procedimiento.

Ahora agreguemos a todas las personas en un [set](https://en.wikipedia.org/wiki/Set_(mathematics)), puede pensar en esto como una tabla en bases de datos relacionales o una colección en bases de datos NoSQL.

```javascript
var people = gun.get('people');
people.set(alice);
people.set(bob);
people.set(carl);
people.set(dave);
```

> Nota: [`.get`](API#get) y [`.put`] (API#put) son la API central de gun, todo lo demás es solo una utilidad conveniente que los envuelve para usos específicos, como [`.set`](API#set) para insertar registros.

Ahora es fácil recorrer nuestra lista de personas.

```javascript
people.map().once(person => console.log('The person is', person));
```

> Nota: Si [`.map`](API#map) no recibe ninguna devolución de llamada, simplemente itera sobre cada elemento de la lista" tal cual ", actuando así como para cada bucle en javascript. Además, todo se evalúa continuamente en GUN, incluido [`.map`](API#map), por lo que se llamará cuando se agreguen nuevos elementos, así como cuando se actualice un elemento. No repite toda la lista cada vez, solo los cambios. Esto es ideal para aplicaciones en tiempo real.

A continuación, queremos agregar una startup en la que trabajan algunas de estas personas. Los datos orientados a documentos hacen un trabajo perfecto al capturar la jerarquía de una empresa. Hagamos eso con lo siguiente:

```javascript
const company = gun.get('startup').put({
  name: "hype",
  profitable: false,
  address: {
    street: "123 Hipster Lane",
    city: "San Francisco",
    state: "CA",
    country: "USA"
  }
});
```

¡Ahora vamos a leerlo!

```javascript
company.once(startup => console.log('The startup:', startup));
```

> Nota: Los datos proporcionados en la devolución de llamada tienen **solo 1 capa de profundidad** para mantener las cosas rápidas. Lo que verá registrado en `startup.address` no es la dirección en sí, sino un puntero a la dirección. Debido a que los documentos pueden ser de cualquier profundidad, GUN solo transmite lo que necesita de forma predeterminada, optimizando así el ancho de banda.

Entonces, ¿qué pasa si realmente desea acceder a la propiedad de la ciudad en la dirección de la empresa? [`.get`](API#get) también le permite recorrer los pares clave/valor en sub-objetos. Toma esto por ejemplo:

```javascript
company.get('address').get('city').once((value, key) => console.log('What is the city?', value))
```

¡Buenas noticias! ¡Acabamos de descubrir que la empresa consiguió financiación y se trasladó a una nueva oficina! Sigamos adelante y actualicémoslo.

```javascript
gun.get('startup').put({ // o podrías hacer `company.put({` en lugar.
  funded: true,
  address: {
    street: '999 Expensive Boulevard'
  }
});
```

> Nota: GUN guarda todo como una actualización parcial, por lo que no tiene que volver a guardar todo el objeto cada vez (de hecho, ¡esto debe evitarse)! **fusiona automáticamente las actualizaciones** para usted haciendo [conflict resolution](Conflict-Resolution-with-Guns) en los datos. Esto nos permite actualizar solo las partes que queremos sin preocuparnos por sobrescribir todo el documento.

Sin embargo, los documentos aislados no son muy útiles. ¡Conectemos cosas y convierta todo en un gráfico!

```javascript
const employees = company.get('employees');
employees.set(dave);
employees.set(alice);
employees.set(bob);

alice.get('spouse').put(bob);
bob.get('spouse').put(alice);

alice.get('spouse').get('employer').put(company);
alice.get('employer').put(company);

dave.get('kids').set(carl);
carl.get('dad').put(dave);

carl.get('friends').set(alice);
carl.get('friends').set(bob);
```
<a name="edges"></a>

> Nota: Podemos tener relaciones 1-1, 1-N, N-N. Por defecto, cada relación es un gráfico "dirigido" (solo va en una dirección), por lo que si desea relaciones bidireccionales, debe guardar explícitamente los datos como si lo fueran (como con Dave y su hijo, Carl). Si desea tener metainformación sobre la relación, simplemente cree un nodo de "borde" al que apunten ambas propiedades. Muchas bases de datos de gráficos hacen esto de forma predeterminada, pero debido a que no todas las estructuras de datos lo requieren, gun deja que usted lo especifique.

Finalmente, leamos algunos datos. Comenzando con obtener una clave / valor, luego navegando a un documento, luego mapeando una tabla, luego atravesando una de las columnas e imprimiendo todos los valores.

```javascript
gun.get('alice')
  .get('spouse')
  .get('employer')
  .get('employees').map()
  .get('name')
  .once((data, key) => console.log('The employee', key, data))
```

Genial, ahora ejecútalo todo junto: http://jsbin.com/webikepoxa/edit?js,console (Presiona "Ejecutar", todos los registros excepto el último han sido comentados).GUN is that easy! And it all syncs in realtime across devices! Imagine what you can build?

 - Ya sea [aprendizaje automático distribuido con Gun](https://github.com/cstefanache/cstefanache.github.io/blob/master/_posts/2016-08-02-gun-db-artificial-knowledge-sharing.md#gundb)!

 - O aplicaciones de IoT con análisis de series temporales y [visualizaciones de datos de temperatura en vivo](https://github.com/Stefdv/gun-ui-lcd#syncing).

 - ¿Qué hay de las [experiencias de realidad virtual multiusurio](https://ovgrid.com) o [aplicaciones React](https://github.com/PsychoLlama/connect-four) como [juegos en línea] (https://github.com/PsychoLlama/Trace)? O [rastreo GPS en tiempo real](https://youtu.be/7ALHtbC9aOM) para drones autónomos que entregan burritos o aplicaciones similares a Uber/Lyft.

 - Tal vez solo desee crear una aplicación de redes sociales, utilizando React/Vue o Webcomponents/Polymer en su lugar. ¡Aprenda mejor sobre los inicios de sesión, la seguridad y la autenticación P2P con nuestro [curso intensivo de video explicativo de 1 minuto sobre cifrado](https://gun.eco/explainers/data/security.html)!

Sea lo que sea ([excepto para la banca] (Teorema CAP)), esperamos que esté **emocionado y lo aborde con pistola**! Asegúrese de unirse a la [sala de chat](https://gitter.im/amark/gun) (todos son amables y serviciales allí) y hacer preguntas o quejarse de errores/problemas. O si cree que su empresa podría estar interesada en usar Gun, tenemos excelentes [planes de asociación](https://www.patreon.com/gunDB) (así como algunas opciones de donación, si desea contribuir personalmente con algunos comidas a nuestro estómago)!