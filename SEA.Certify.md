_**ESTE ES UN MÉTODO EXPERIMENTAL PRINCIPAL CON APOYO COMUNITARIO QUE PUEDE CAMBIAR EL COMPORTAMIENTO API SIN ADVERTENCIA EN CUALQUIER VERSIÓN FUTURA.**_

¿Quiere permitir que alguien escriba en partes de su gráfico usando su propio par de claves? Sí, esta función es para ti. Con SEA.certify, puede **crear un Certificado y entregárselo a las personas a las que les permita escribir en su propio gráfico**. Un certificado es un texto sin formato que describe **QUIÉN** tiene derecho a escribir en su gráfico, y **DÓNDE** puede escribir, y hasta **CUÁNDO**. No es necesario encriptar el certificado, porque debe ser legible por todos y todos los pares para que todos/todos los pares puedan sincronizar las escrituras entrantes (usando _**gun.put (data, null, {opt: {cert : certificado}})**_).

Su pub no se mostrará en el Certificado. Nadie sabe quién creó un certificado. Cuando el Certificado se utiliza en una función gun.put, SEA lo verificará con el pub del propietario del gráfico.

# CÓMO USAR SEA.CERTIFY

```javascript
SEA.certify(certificants, patterns, authority, cb, opt)
```

* **certificants**: Certificantes del Certificado. Estas son las personas a las que les permite escribir en su propio gráfico. Esto podría ser:
  * Todos _**[string]**_: '*' <-- El símbolo de estrella significa todos/comodín.
  * Un grupo de personas _**[Array]**_: [Bob.pub, Dave.pub, Lili] <-- _Lili_ es un objeto que contiene _pub_ como una llave, y SEA.certify buscará _Lili.pub_.
  * Una persona _**[String || Object]**_: Pub de una persona (ie. Bob.pub), o un objeto que contiene _pub_ como una llave (ie. solo Bob).

* **patterns** _**[String || Array]**_: Las reglas del Certificado. Estas reglas son RegEx (Regular Expressions). Estas reglas se utilizan para verificar **path**. **Path es un string que está detrás de tu Pub** cuando alguien intenta poner datos en tu gráfico. Por ejemplo, Bob está intentando ejecutar gun.put como este:
 
```
gun.get('~'+YourPub).get('private').get('deep').get('deeper').put('secret')
```

 En este caso, el Path es ```private/deep/deeper```. Algunos ejemplos de patrones:

```javascript
.* // every WHERE (En todas partes)

^inbox.* // debe comenzar con "inbox" y luego cada WHERE después de "inbox". "get('inbox').get('Alice').get('secret').put('abc')" y "get('inbox').get('Bob').get('sensitive').put('something')" ESTAN TODOS OK.

^inbox\/Bob$ // ONLY "get('inbox').get('Bob').put('something')" is OK, "get('inbox').get('Bob').get('deeper').put('something')" NO ESTÁ BIEN

[^inbox.*, ^projects.*, ^employees.*] // un Array de patterns/rules
```

* **authority**: Autoridad certificadora ó Emisor del certificado. Esta es tu priv, o tu Par de claves.

* **cb**: Una función callback que se ejecuta después de que se crea un certificado.

* **opt**: Opciones del certificado. _Opt_ es un objeto que describe CUÁNDO vence el Certificado, y una LISTA NEGRA en caso de que desee revocar el acceso que le dio a alguien.
  * **opt.expiry** **[Integer || Float]**: Una marca de tiempo (ie. _Date.now()+10000_ or _Gun.state()+10000_) para configurar el Certificado para que expire en el futuro.
    * Si **opt.expiry** NO ESTÁ CONFIGURADO, el Certificado es válido PERMANENTEMENTE, ¡y esto es peligroso!
  * **opt.blacklist** **[String]**: Una lista negra, en caso de que desee revocar _ie. Bob_ después de darle el Certificado.
    * Si **opt.blacklist** starts WITH '~', _ie. '~AlicePub/blacklist'_, SEA lo buscará en

``` gun.get('~AlicePub/blacklist').get(Bob.pub).once(value => value === true || value === 1) ```

    * Si **opt.blacklist** comienza SIN '~', _ie. 'blacklist'_, SEA lo buscará en 

```gun.get('~YourPub').get('blacklist').get(Bob.pub).once(value => value === true || value === 1)```

    * Si SEA encuentra el **value** and it equals **true** ó **1**, entonces Bob está en la lista negra y SEA no sincronizará sus escrituras.

# ALGUNOS EJEMPLOS

```javascript
var Alice = await SEA.pair()
var AliceHusband = await SEA.pair()
var Bob = await SEA.pair()
var Dave = await SEA.pair()

// Alice quiere permitir que Bob y Dave usen la escritura en su "bandeja de entrada" e "historias" HASTA EL MAÑANA
// Del lado de Alice:
var certificate = await SEA.certify([Bob.pub, Dave.pub], ['^inbox.*', '^stories.*'], Alice.priv, null, {expiry: Gun.state()+(60*60*24*1000), blacklist: 'blacklist'})

// Ahora, del lado de Bob/Dave, pueden escribir en el gráfico de Alice usando gun.put:
gun.get('~'+Alice.pub).get('inbox').get('deeper').put('hello world', null, {opt: {cert: certificate}}) // {opt: {cert: certificate}} así es como se usa el Certificado en gun.put

// Ahora Alice quiere revocar el acceso de Bob. Tiene DOS OPCIONES. La OPCIÓN 1 es administrar la lista negra por sí misma.
user.get('blacklist').get(Bob.pub).put(true) // OPTION 1: Ella gestiona directamente su lista negra, en su gráfico.

// OPCIÓN 2: Alice podría apuntar la lista negra al gráfico de su esposo:
user.get('blacklist').put({'#': '~'+AliceHusband.pub+'/blacklist'})

// Ahora, por parte de AliceHusband, ÉL puede agregar a Bob a su lista negra:
user.get('blacklist').get(Bob.pub).put(true)
```