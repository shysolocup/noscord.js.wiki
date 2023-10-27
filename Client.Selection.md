creates a new select menu<br>
type: `AeplSubClass`<br><br>
```js
let selection = new client.Selection({
    id: "question",
    label: "True/False",
    options: [
        {
            label: "True",
            value: "true",
            description: "if the answer is true"
        },

        {
            label: "False",
            value: "false",
            description: "if the answer is false"
        }
    ]
});
```

### [source](https://github.com/paigeroid/noscord.js/blob/main/src/Services/ComponentService/components/Selection.js)

<br> <h1> [🢀 Back](https://github.com/paigeroid/noscord.js/wiki/Client) </h1>