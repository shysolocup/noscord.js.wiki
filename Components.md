section for creating and editing message components like embeds, buttons, select menus, and action rows<br>
type: `AeplSubClass`<br>

```js
client.import("components");

let embed = new Embed({
    title: "Test Question",
    description: "is this real?",
});


let row = new Row([
    new Button({ id: "true", name: "True", style: "success" }),
    new Button({ id: "false", name: "False", style: "danger" })
]);
```

### [source](https://github.com/paigeroid/noscord.js/tree/main/src/Services/ComponentService)

<br>

| <h3>Classes</h3> |
| - |
| [🛈](https://github.com/paigeroid/noscord.js/wiki/Components.Embed) Embed |
| [🛈](https://github.com/paigeroid/noscord.js/wiki/Components.Button) Button |
| [🛈](https://github.com/paigeroid/noscord.js/wiki/Components.Selection) Selection |
| [🛈](https://github.com/paigeroid/noscord.js/wiki/Components.Row) Row |

<br> <h1> [🢀 Back](https://github.com/paigeroid/noscord.js/wiki) </h1>