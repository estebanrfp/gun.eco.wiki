Creemos una aplicación simple Hello World en 1 archivo pequeño que contendrá nuestro código HTML y JS:

> Este editor tiene una vista previa en vivo. Puede cambiar el código y ver el resultado de inmediato.

```html
::: {codepen: 'link', tab1: 'codemirror'} :::
<html>
  <body>
    <h1>Hello</h1>
    <p>What is your name?</p>
    <form><input><button>Submit</button></form>

    <script src="https://cdn.jsdelivr.net/npm/gun/examples/jquery.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/gun/gun.js"></script>
    <script>
      var gun = Gun()

      $('form').on('submit', function (event) {
        event.preventDefault()
        var input = $('form').find('input')
        gun.get('hello').put({ name: input.val() });
        input.val('')
      })

      gun.get('hello').on(function(data, key) {
        var h1 = $('h1')
        h1.text('Hello ' + data.name)
      })
    </script>
  </body>
</html>
```

Pruébelo pero ingrese su nombre arriba. El mensaje de saludo mostrará su nombre.

Ahora actualice toda la página. Después de la actualización, su nombre seguirá allí, ya que GUN lo cargará por usted.

### Que esta pasando?

Primero cargamos GUN con `<script src="https://cdn.jsdelivr.net/npm/gun/gun.js"></script>` e inicializar con `var gun = Gun()`.

Luego, cada vez que el usuario envía un nuevo nombre `$('form').on` Actualizamos el nodo GUN con un objeto `{ name: input.val() }` que nosotros `put` en la llave `'hello'` con `gun.get('hello').put(...)`.

Finally, by using `gun.get('hello').on(...)` we get realtime updates each time the `'hello'` node changes, so we can display it in the `h1`.

Notice that when we refresh the page `gun.get('hello').on(...)` is called automatically because GUN knows there is data already existing on the `'hello'` node.

### Next up?

 - Figure out how to best use this documentation system in [the next step](Next-Steps).
 - Watch the 2 minute [Crash Course](Crash-Course)?.
 - Hands-on learn answers to all your questions in [THE INTERACTIVE TUTORIAL](Todo-Dapp)!