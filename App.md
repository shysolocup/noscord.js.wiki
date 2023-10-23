```js
client.import("app");


// colors
app.colors;


// time parse
app.parse("5s"); // 5
app.parse("5m"); // 300

app.parseMs("5s"); // 5,000
app.parseMs("5m"); // 300,000


// random
app.random.int(1, 5);
app.random.choice([ "a, "b", "c" ])


// sleep
await app.sleep("5s");


// timestamp
new Timestamp()

let dt = new Date();
new Timestamp(dt);
```

<br>

| <h3>Properties</h3> | <h3>Methods</h3> | <h3>Classes</h3> |
| - | - | - |
| [🛈](https://github.com/paigeroid/noscord.js/wiki/App.colors) colors | [🛈](https://github.com/paigeroid/noscord.js/wiki/App.parse()) parse() | [🛈](https://github.com/paigeroid/noscord.js/wiki/App.Timestamp) Timestamp |
| [🛈](https://github.com/paigeroid/noscord.js/wiki/App.random) random | [🛈](https://github.com/paigeroid/noscord.js/wiki/App.parseMs()) parseMs() | |
| | [🛈](https://github.com/paigeroid/noscord.js/wiki/App.sleep()) sleep() | |

<br> <h1> [🢀 Back](https://github.com/paigeroid/noscord.js/wiki) </h1>