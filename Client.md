# Client

```js
const { Client } = require('noscord.js');

const client = new Client({ intents: /* intents here */ });
```

<br>

| <h3>Properties</h3> | <h3>Methods</h3> | <h3>Internals</h3> |
| - | - | - |
| token    | import()   | _base      |
| user     | login()    | _handler   |
| commands | logout()   | _defEvents |
| events   | restart()  | _defPerms  |
| services | on()       | _custPerms |
| types    | off()      |            |
|          | onPress()  |            |
|          | onSubmit() |            |