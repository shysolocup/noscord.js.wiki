<table>
<tr><td>

service class for creating addons

<table>

<tr><td> JS </td></tr>
<tr><td>

```js
const { Client } = require('noscord.js');                
const client = new Client();

client.import("addons");

addons.create("Example", "ex", class {
    constructor() {
        this.id = this.parent.user.id;
    }

    reverse() {

    }
});

client.import("ex");

ex.
```

</td></tr>
</table>

</td><td> 

`AeplSubClass`

</td><td>

- [src / Services / AddonService](https://github.com/paishee/noscord.js/tree/main/src/Services/AddonService)
- [src / Client / index.js](https://github.com/paishee/noscord.js/blob/main/src/Client/index.js)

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
</th><th>
<h3>  Internals  </h3>
</th></tr>



[comment]: <> ( 1st row )


<tr><td>

[comment]: <> (Method)
[🛈](https://github.com/paishee/noscord.js/wiki/AddonService.create()) create()
</td><td>

[comment]: <> (Class)
[🛈](https://github.com/paishee/noscord.js/wiki/Addon) Addon
</td><td>



</table>

<br> <h1> [🢀 Back](https://github.com/paigeroid/noscord.js/wiki/Client) </h1>