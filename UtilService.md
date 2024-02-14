<table>
<tr><td>

service class for general utilities such as<br>
- randomization
- code generation
- timestamp creation
- colors<br>

</td><td> 

`AeplSubClass`

</td><td>

- [src / Services / UtilService](https://github.com/paishee/noscord.js/tree/main/src/Services/UtilService)
- [src / Client / index.js](https://github.com/paishee/noscord.js/blob/main/src/Client/index.js)

</td></tr>

</table>

<table>

<tr><td> JS </td></tr>
<tr><td>

```js
const { Client } = require('noscord.js');                
const client = new Client();

client.import("util");

client.on("ready", async () => 
    util.random.int(1, 5); // 2
    util.random.choice([ "a", "b", "c"]); // "c"

    await util.sleep("1s");

    util.parse("1m"); // 60
    util.parseMs("1m"); // 60000

    util.colors.blurple; // "#7289da"

    util.genCode(9); // "ij7elwolz"

    let ts = new Timestamp();
    console.log(ts.relative); // "<t:1543392060:R>"
});
```

</td></tr>
</table>


<table>

[comment]: <> ( top row )

<tr><th>
<h3>  Methods  </h3>
</th><th>
<h3>  Classes  </h3>
</th></tr>



[comment]: <> ( 1st row )


<tr><td>

[comment]: <> (Method)
[🛈](https://github.com/paishee/noscord.js/wiki/AddonService.create()) create()
</td><td>

[comment]: <> (Class)
[🛈](https://github.com/paishee/noscord.js/wiki/Addon) Addon
</td></tr>



</table>

<br> <h1> [🢀 Back](https://github.com/paishee/noscord.js/wiki/Client) </h1>

section for general utilities like random stuff, code generation, timestamps, colors<br>
type: `AeplSubClass`<br>

```js
client.import("util");
```

### [source](https://github.com/paigeroid/noscord.js/tree/main/src/Services/UtilService)

<br>

| <h3>Properties</h3> | <h3>Methods</h3> | <h3>Classes</h3> |
| - | - | - |
| [🛈](https://github.com/paigeroid/noscord.js/wiki/Util.colors) colors | [🛈](https://github.com/paigeroid/noscord.js/wiki/Util.parse()) parse() | [🛈](https://github.com/paigeroid/noscord.js/wiki/Util.Timestamp) Timestamp |
| [🛈](https://github.com/paigeroid/noscord.js/wiki/Util.random) random | [🛈](https://github.com/paigeroid/noscord.js/wiki/Util.parseMs()) parseMs() | [🛈](https://github.com/paigeroid/noscord.js/wiki/Util.Numer) Numer |
| | [🛈](https://github.com/paigeroid/noscord.js/wiki/Util.sleep()) sleep() | [🛈](https://github.com/paigeroid/noscord.js/wiki/Util.Pad) Pad |
| | [🛈](https://github.com/paigeroid/noscord.js/wiki/Util.numer()) numer() | |
| | [🛈](https://github.com/paigeroid/noscord.js/wiki/Util.pad()) pad() | |
| | [🛈](https://github.com/paigeroid/noscord.js/wiki/Util.snowflake()) snowflake() | |

<br> <h1> [🢀 Back](https://github.com/paigeroid/noscord.js/wiki) </h1>