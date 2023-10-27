```js
client.import("app");


// colors
app.colors.blurple; // '#7289da'
app.colors.new_blurple; // '#5865f2'


// numers
app.numer(2500); // "2,500"
app.numer(2500, { round: 2 }); // "2,500.00"
app.numer(2500, { currency: "🐢" }); // "🐢2,500"


// time parse
app.parse("5s"); // 5
app.parse("5m"); // 300

app.parseMs("5s"); // 5,000
app.parseMs("5m"); // 300,000


// random
app.random.int(1, 5);
app.random.choice([ "a, "b", "c" ])


// genCode
app.genCode(); // 28a2y
app.genCode(9); 52j2r3j5s


// sleep
await app.sleep("5s");


// timestamp
new Timestamp()

let dt = new Date();
new Timestamp(dt);
```

### [source](https://github.com/paigeroid/noscord.js/tree/main/src/Services/AppService)

<br>

| <h3>Properties</h3> | <h3>Methods</h3> | <h3>Classes</h3> |
| - | - | - |
| [🛈](https://github.com/paigeroid/noscord.js/wiki/App.colors) colors | [🛈](https://github.com/paigeroid/noscord.js/wiki/App.parse()) parse() | [🛈](https://github.com/paigeroid/noscord.js/wiki/App.Timestamp) Timestamp |
| [🛈](https://github.com/paigeroid/noscord.js/wiki/App.random) random | [🛈](https://github.com/paigeroid/noscord.js/wiki/App.parseMs()) parseMs() | [🛈](https://github.com/paigeroid/noscord.js/wiki/App.Numer) Numer |
| | [🛈](https://github.com/paigeroid/noscord.js/wiki/App.sleep()) sleep() | |
| | [🛈](https://github.com/paigeroid/noscord.js/wiki/App.numer()) numer() | |

<br> <h1> [🢀 Back](https://github.com/paigeroid/noscord.js/wiki) </h1>