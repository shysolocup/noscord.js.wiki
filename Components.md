section for creating and editing message components like embeds, buttons, select menus, and action rows<br>
type: `AeplSubClass`<br>

```js
client.import("components");


// question embed
let embed = new Embed({
    header: { text: "Test Question", size: 2 },
    description: "is this real?",

    fields: [
		
        // line 1
            { name: "A)", value: "yes", line: 1 },
            new Blank({ line: 1 }), // creates a blank space between A and B
            { name: "B)", value: "no", line: 1 },

		
        // line 2
            { name: "C)", value: "probably", line: 2 },
	    new Blank({ line: 2 }), // creates a blank space between C and D
	    { name: "D)", value: "maybe", line: 2 },
		
    ],

    footer: "(the answer is B)"
});


// top row of buttons
let top = new Row([
    new Button({ id: "answer_a", label: "A", style: "primary" }),
    new Button({ id: "answer_b", label: "B", style: "primary" }),
]);


// bottom row of buttons
let bottom = new Row([
    new Button({ id: "answer_c", label: "C", style: "primary" }),
    new Button({ id: "answer_d", label: "D", style: "primary" }),
]);
```

### [source](https://github.com/paigeroid/noscord.js/tree/main/src/Services/ComponentService)

<br>

| <h3>Classes</h3> | <h3>Internals</h3>
| - | - |
| [🛈](https://github.com/paigeroid/noscord.js/wiki/Components.Embed) Embed | [🛈](https://github.com/paigeroid/noscord.js/wiki/Components._fieldForm()) _fieldForm() |
| [🛈](https://github.com/paigeroid/noscord.js/wiki/Components.Button) Button |
| [🛈](https://github.com/paigeroid/noscord.js/wiki/Components.Selection) Selection |
| [🛈](https://github.com/paigeroid/noscord.js/wiki/Components.Row) Row |
| [🛈](https://github.com/paigeroid/noscord.js/wiki/Components.Blank) Blank |

<br> <h1> [🢀 Back](https://github.com/paigeroid/noscord.js/wiki) </h1>