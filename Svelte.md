# ¿Quieres usar GUN con Svelte?

Aquí hay un ejemplo rápido de lo hermosa que puede ser una integración GUN + Svelte:

```html
<script>
// ./src/App.svelte
import { gun } from "./svelte-gun.js"
const cats = gun.get("pets").get("cats").map()

let catName = ""
</script>

{#each $cats as [key, cat]}
    <div key={key} id={key}>{cat.name}</div>
{/each}

<input bind:value={catName} on:submit={() => cats.set({ name: catName })} />
```

 > Para ver este enfoque en acción, verifique el [Svelte REPL](https://svelte.dev/repl/3c87b6cae4da4382b02d85c961490719?version=3.22.3).

Antes de mostrarte el [magic](#magic), repasemos una integración más detallada & un [tutorial](#tutorial) so you para que puedas entender lo que está sucediendo.

 > O si quieres comenzar con un [ejemplo de aplicación de chat](https://github.com/vnglst/svelte-gundb-chat), ¡Mira este repositorio!

## Guía

Svelte tiene un [enfoque de reactividad](https://svelte.dev/blog/svelte-3-rethinking-reactivity) eso se combina muy bien con GUN, ya que puedes usar gun directamente como una tienda dentro de los componentes Svelte. Como resultado, puede enlazar fácilmente los datos de GUN a Svelte de una manera que se siente como JavaScript vainilla, y es similar a los ejemplos de vainilla utilizados en la mayoría de la documentación de GUNs.

Mira los ejemplos a continuación o prueba tu suerte de una manera simple [ejemplo de todos con el Svelte REPL](https://svelte.dev/repl/634ff063c3424bb9a203bd38cbaa2d73?version=3.16.4):

## Crea tus propios enlaces de Gun
En ocasiones, preferiría usar una tienda para realizar un procesamiento adicional de los datos de Gun, por ejemplo, para representar una fecha con un formato específico.

Tenemos dos enfoques recomendados para vincular datos a GUN con tiendas personalizadas. Uno para usar directamente en componentes Svelte y otro para escribir tiendas que se pueden reutilizar en todos los componentes.

#### Usando GUN en un solo componente
El enfoque recomendado para vincular datos de GUN directamente a un componente Svelte es este:
```javascript
<script>
import { gun } from "./gunSetup.js" // Solo inicializa GUN una vez

// Inicializar una variable para almacenar datos de GUN
let store = {}

// Configure un evento listener GUN para actualizar el valor
gun.get("cats").map().on(function(data, key) {
    if (data) {
        store[key] = data
    } else {
        // gun.map() can return null (deleted) values for keys
        // if so, this else clause will update your local variable
        delete store[key]
        store = store
    }
})

// Reshape data to convenient variables for the view
$: cats = Object.entries(store)
</script>

{#each cats as [key, cat]}
<div>{cat.name}</div>
{/each}
```

Svelte will watch for updates to the `store` variable, and since we use the label `$` with the `cats` variable it will update the UI when both variables changes.

This approach only works in compiled `.svelte` files, since Svelte wraps the variables with the `invalidate()` function which will tell the components to update once the variables change.

#### Adding a Svelte store for GUN data
Luckily, we can add our own subscriber system in regular `.js` files by writing our own custom store. This approach is easy to work with, since you can easily add your own custom methods to write GUN data or even adding more `gun.get()` calls for nested data.

The store below is a simplified version of the official Svelte `writable` store. You can also check it out in the [interactive demo](https://svelte.dev/repl/53ecf1dc52c245faba204f3ca94d5cde?version=3.16.5)

```javascript
// stores.js
import Gun from "gun/gun"
const gun = Gun()

function customStore(ref, methods = {}) {
  const store = {}
  const subscribers = []

  // Add a listener to GUN data
  ref.on(function(data, key) {
      /* If the ref._get matches the data key it means we are getting
       * data from a call to gun.get(), and so we don't need the store
       * to be an object with nested data. Otherwise we are getting data
       * from a call to map() and should nest the data in an object
       */
      if (ref._.get === key) {
        store = data
      } else if (!data) {
        /* This clause will not work as intended on null values / false / 0
         * if you use such data consider subscribing to a parent node instead
         * eg. gun.get("temperature") instead of gun.get("temperature").get("value").
         * Or you can pass a validate() function (TODO: add example)
         */
        delete store[key]  
      } else {
         store[key] = data
      }
      // Tell each subscriber that data has been updated
      for (let i = 0; i < subscribers.length; i += 1) {
        subscribers[i](store)
      }
  })
  

  function subscribe(subscriber) {
    subscribers.push(subscriber)
    
    // Publish initial value
    subscriber(store)

    // return cleanup function to be called on component dismount
    return () => {
      const index = subscribers.indexOf(subscriber)
      if (index !== -1) {
        subscribers.splice(index, 1)
      }
      if (!subscribers.length) {
        ref.off()
      }
    }
  }

  return { ...methods, subscribe }
}

const ref = gun.get("messages")
export const messages = customStore(ref.map(), {
  add: text => ref.set({ text, sender: "moi", icon: "😺" }),
  delete: key => ref.get(key).put(null)
})
```

Este patrón hace un marcado muy limpio en el componente mismo

```html
<script>
import { messages } from "./stores.js"
</script>

<input placeholder="write message" on:change={e => messages.add(e.target.value) && (e.target.value = "")} />

{#each Object.entries($messages) as [key, {sender, text, icon}] (key)}
<div style="padding: .4rem">
  {icon} {sender}: {text}
  <a href="#" on:click|preventDefault={() => messages.delete(key)}>delete</a>
</div>
{/each}
```

## Tutorial
En este tutorial crearemos una aplicación de tareas muy básica.

Antes de comenzar, debe estar familiarizado con Svelte y sus API, ya que solo nos centraremos en el enlace de datos a GUN.

### Step 1 - Set up GUN

Creemos un nuevo archivo llamado `initGun.js`. Es mejor hacer esto en un archivo separado, ya que solo desea inicializar Gun una vez. Importaremos el objeto de arma en los componentes Svelte de este archivo.

```javascript
// initGun.js
import Gun from "gun/gun"
export const gun = Gun()
```

```html
// App.svelte
<script>
import { gun } from "./initGun.js"
</script>
```

### Step 2 - Crear una entrada para agregar Todos
```html
// App.svelte
<script>
// ...

let input = ""
const create = () => gun.get("todos").key(input).put({ title: input, done: false })
</script>

<input placeholder="Add todo" bind:value={input} />
<button on:click={e => create() && (e.target.value = "")}>Add</button>
```

### Step 3 - List Todos from GUN
```html
// App.svelte
<script>
// ...

let store = {}
gun.get("todos").map().on(function(data, key) {
    if (data) {
        store[key] = data
    } else {
        // gun.map() can return null (deleted) values for keys
        // si es así, esta cláusula más actualizará su variable local
        delete store[key]
        store = store
    }
})

// Esta sintaxis te resultará familiar si completaste el tutorial oficial de Svelte
// Convertiremos la tienda a una lista ordenada que se puede iterar en la vista
$: todos = Object.entries(store).sort((a, b) => a[1].done)
</script>

{#each todos as [key, todo]}
<div id={key}>
    {todo.title} {todo.done ? "😺" : "😾"}
</div>
{/each}
```

### Step 4 - Agregar acciones de actualización y eliminación
```html
<script>
// ...
const update = (key, value) => gun.get(key).get("done").put(value)
const remove = key => gun.get(key).put(null)
</script>

{#each todos as [key, todo]}
<div id={key}>
    <input type="checkbox" checked={todo.done} on:change={() => update(key, !todo.done)} />
    {todo.title} <a href="/" on:click|preventDefault={() => remove(key)}>remove</a> {todo.done ? "😺" : "😾"}
</div>
{/each}
```

¡Y ahora hemos terminado! [Compruébalo en el Svelte REPL](https://svelte.dev/repl/84cccb9fff64494bbec852922940ea23?version=3.16.5)

## Utilizando Svelte's writable/readable stores
También puede fusionar GUN con las tiendas propias de Svelte, pero son más difíciles de trabajar en comparación con el uso de la tienda personalizada en el ejemplo (recomendado) en la parte superior de esta página.

### Ejemplo simple con escritura

```javascript
// stores.js
import { gun } from "./initGun.js"
import { writable } from "svelte/store"

function createStore(ref, initialValue) {
    const { set, subscribe } = writable(initialValue)
    ref.on(set)
    return {
        subscribe
    }
}

const todosRef = gun.get("todos")
export const todos = createStore(todosRef, {})
```

### Fusionada con la tienda de escritura de Svelte
```javascript
// stores.js
import { gun } from "./initGun.js"
import { writable } from "svelte/store"

function createMapStore(ref) {
    const { update, subscribe } = writable({})
    ref.on(function(data, key) {
        if (data) {
            update(store => ({...store, [key]: data}))
        } else {
            update(store => {
                delete store[key]
                return store
            })
        }
    })        

    return {
        subscribe,
        update: (key, value) => ref.get(key).put(value)
    }
}

const todosRef = gun.get("todos").map()
export const todos = createMapStore(todosRef, {})
```

 ## Magic

¿Curioso de cómo funcionó el magnífico ejemplo de inicio rápido? Bueno, resulta que Svelte busca un atributo `.subscribe`, por lo que podemos engañar a Svelte para que tire directamente de GUN agregando esta extensión especial:

```javascript
// ./src/svelte-gun.js
import Gun from "gun/gun"

Gun.chain.subscribe = function(publish) {
  var gun = this
  var at = gun._
  var isMap = !!at && !!at.back && !!at.back.each

  if (isMap) {
    var store = new Map()
    publish(Array.from(store))
    gun = gun.on((data, _key, as) => {
      var key = _key || ((data||{})._||{})['#'] || as.via.soul
      if (data === null) {
        store.delete(key)
      } else {
        store.set(key, data)
      }
      publish(Array.from(store))
    })
  } else {
    gun = gun.on(data => publish(data))
  }

  return gun.off()
}
export const gun = Gun()
export default Gun
```
Ahora Svelte se retirará automáticamente de él. ¡Ciertamente hace que escribir aplicaciones Svelte con GUN sea fácil! Pero esperamos que haya disfrutado tanto la integración detallada como la mágica.

---
¿Algo que agregar? [Add more to this article](https://github.com/amark/gun/wiki/Svelte/_edit)! 