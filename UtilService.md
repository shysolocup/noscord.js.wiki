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
<h3>  Properties  </h3>
</th><th>
<h3>  Methods  </h3>
</th><th>
<h3>  Classes  </h3>
</th></tr>



[comment]: <> ( 1st row )


<tr><td>

[comment]: <> (Property)
[🛈](https://github.com/paishee/noscord.js/wiki/UtilService.colors) colors
</td><td>

[comment]: <> (Method)
[🛈](https://github.com/paishee/noscord.js/wiki/UtilService.parse()) parse()
</td><td>

[comment]: <> (Class)
[🛈](https://github.com/paishee/noscord.js/wiki/Timestamp) Timestamp
</td></tr>


[comment]: <> ( 2nd row )


<tr><td>

[comment]: <> (Property)
[🛈](https://github.com/paishee/noscord.js/wiki/UtilService.random) random
</td><td>

[comment]: <> (Method)
[🛈](https://github.com/paishee/noscord.js/wiki/UtilService.parseMs()) parseMs()
</td><td>

[comment]: <> (Class)
[🛈](https://github.com/paishee/noscord.js/wiki/Numer) Numer
</td></tr>


[comment]: <> ( 3rd row )


<tr><td>

[comment]: <> (Property)
</td><td>

[comment]: <> (Method)
[🛈](https://github.com/paishee/noscord.js/wiki/UtilService.sleep()) sleep()
</td><td>

[comment]: <> (Class)
[🛈](https://github.com/paishee/noscord.js/wiki/Pad) Pad
</td></tr>


[comment]: <> ( 4th row )


<tr><td>

[comment]: <> (Property)
</td><td>

[comment]: <> (Method)
[🛈](https://github.com/paishee/noscord.js/wiki/UtilService.numer()) numer()
</td><td>

[comment]: <> (Class)
</td></tr>


[comment]: <> ( 5th row )


<tr><td>

[comment]: <> (Property)
</td><td>

[comment]: <> (Method)
[🛈](https://github.com/paishee/noscord.js/wiki/UtilService.pad()) pad()
</td><td>

[comment]: <> (Class)
</td></tr>

</table>


</td></tr>
</table>

<br> <h1> [🢀 Back](https://github.com/paishee/noscord.js/wiki/Client) </h1>