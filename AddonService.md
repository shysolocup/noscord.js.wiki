section for creating addons to be imported<br>
type: `AeplSubClass`<br>

```js
client.import("addons");


addons.create("CoolService", "cool", class {
    constructor() {
        this.client = this.parent;
        
        this.data = [1, 2, 3];
    }
});


client.import("cool");


console.log(cool.data);
```

### [source](https://github.com/paigeroid/noscord.js/tree/main/src/Services/AddonService)

<br>

| <h3>Methods</h3> | <h3>Classes</h3> |
| - | - |
| [🛈](https://github.com/paigeroid/noscord.js/wiki/Addons.create()) create() | [🛈](https://github.com/paigeroid/noscord.js/wiki/Addons.Addon) Addon |

<br> <h1> [🢀 Back](https://github.com/paigeroid/noscord.js/wiki) </h1>