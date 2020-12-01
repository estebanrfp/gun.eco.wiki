_**THIS IS AN EARLY EXPERIMENTAL COMMUNITY SUPPORTED METHOD THAT MAY CHANGE API BEHAVIOR WITHOUT WARNING IN ANY FUTURE VERSION.**_

Do you want to allow someone to write to parts of your graph using their own key pair? Yes, this feature is for you. With SEA.certify, you can **create a Certificate and give it to the people that you allow to write to your own graph**. A Certificate is a plain text that describe **WHO** have the right to write to your graph, and **WHERE** they can write, and until **WHEN**. You don't need to encrypt the Certificate, because it must be readable by everyone and every peer so that everyone/every-peer could sync the incoming writes (using _**gun.put(data, null, {opt: {cert: certificate}})**_).

Your pub won't be shown in the Certificate. No one knows who created a Certificate. When the Certificate is used in a gun.put function, it will be verified by SEA against the pub of the graph owner.

# HOW TO USE SEA.CERTIFY

```javascript
SEA.certify(certificants, patterns, authority, cb, opt)
```

* **certificants**: Certificants of the Certificate. These are the people you allow to write to your own graph. This could be:
  * Everyone _**[string]**_: '*' <-- Star symbol means everyone/wildcard.
  * A group of people _**[Array]**_: [Bob.pub, Dave.pub, Lili] <-- _Lili_ is an Object that contains _pub_ as a key, and SEA.certify will look for _Lili.pub_.
  * A person _**[String || Object]**_: Pub of a person (ie. Bob.pub), or an Object that contains _pub_ as a key (ie. just Bob).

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