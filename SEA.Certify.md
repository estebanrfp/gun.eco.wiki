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

* **patterns** _**[String || Array]**_: The rules of the Certificate. These rules are RegEx (Regular Expressions). These rules are used to check against **path**. **Path is a string that stands after your Pub** when someone tries to put data to your graph. For example, Bob is trying to run a gun.put like this: ```gun.get('~'+YourPub).get('private').get('deep').get('deeper').put('secret')```. In this case, the Path is ```private/deep/deeper```. Some examples of patterns:
```javascript
.* // every WHERE

^inbox.* // must starts with "inbox" and then every WHERE after "inbox". "get('inbox').get('Alice').get('secret').put('abc')" and "get('inbox').get('Bob').get('sensitive').put('something')" ARE ALL OK.

^inbox\/Bob$ // ONLY "get('inbox').get('Bob').put('something')" is OK, "get('inbox').get('Bob').get('deeper').put('something')" IS NOT OK

[^inbox.*, ^projects.*, ^employees.*] // an Array of patterns/rules
```

* **authority**: Certificate Authority or Certificate Issuer. This is your priv, or your key pair.

* **cb**: A callback function that runs after a Certificate is created.

* **opt**: Options of the Certificate. _Opt_ is an object that describe WHEN the Certificate expires, and a BLACKLIST in case you want to revoke access that you gave to someone.
  * **opt.expiry** **[Integer || Float]**: A timestamp (ie. _Date.now()+10000_ or _Gun.state()+10000_) to set the Certificate to expires in the future.
    * If **opt.expiry** IS NOT SET, the Certificate is valid PERMANENTLY, and this is dangerous!
  * **opt.blacklist** **[String]**: A blacklist, in case you want to revoke _ie. Bob_ after giving him the Certificate.
    * If **opt.blacklist** starts WITH '~', _ie. '~AlicePub/blacklist'_, SEA will look for it at ```gun.get('~AlicePub/blacklist').get(Bob.pub).once(value => value === true || value === 1)```
    * If **opt.blacklist** starts WITHOUT '~', _ie. 'blacklist'_, SEA will look for it at ```gun.get('~YourPub').get('blacklist').get(Bob.pub).once(value => value === true || value === 1)```
    * If SEA finds the **value** and it equals **true** or **1**, then Bob is blacklisted and SEA won't sync his writes.

# SOME EXAMPLES

```javascript
var Alice = await SEA.pair()
var AliceHusband = await SEA.pair()
var Bob = await SEA.pair()
var Dave = await SEA.pair()

// Alice wants to allow Bob and Dave to use write to her "inbox" and "stories" UNTIL TOMORROW
// On Alice's side:
var certificate = await SEA.certify([Bob.pub, Dave.pub], ['^inbox.*', '^stories.*'], Alice.priv, null, {expiry: Gun.state()+(60*60*24*1000), blacklist: 'blacklist'})

// Now on Bob/Dave's side, they can write to Alice's graph using gun.put:
gun.get('~'+Alice.pub).get('inbox').get('deeper').put('hello world', null, {opt: {cert: certificate}}) // {opt: {cert: certificate}} is how you use Certificate in gun.put

// Now Alice wants to revoke access of Bob. She has TWO OPTIONS. OPTION 1 is to manage the blacklist by herself.
user.get('blacklist').get(Bob.pub).put(true) // OPTION 1: She directly manages her blacklist, in her graph.

// OPTION 2: Alice could point the blacklist to her husband's graph:
user.get('blacklist').put({'#': '~'+AliceHusband.pub+'/blacklist'})

// Now on AliceHusband's side, HE can add Bob to his blacklist:
user.get('blacklist').get(Bob.pub).put(true)
```