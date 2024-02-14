creates a new template event<br>
type: `AeplSubClass`<br><br>
```js
let event = new events.Event();
client.events.push("name", event);


client.on("name", (a, b) => {
    console.log(a, b); // 1 2
});


event.fire(1, 2);
```

### [source](https://github.com/paigeroid/noscord.js/blob/main/src/Services/EventService/Event.js)

<br>

| <h3>Properties</h3> | <h3>Methods</h3>
| - | - |
| [🛈](https://github.com/paigeroid/noscord.js/wiki/Events.Event.listeners) listeners | [🛈](https://github.com/paigeroid/noscord.js/wiki/Events.Event.listen()) listen() |
| | [🛈](https://github.com/paigeroid/noscord.js/wiki/Events.Event.fire()) fire() |

<br> <h1> [🢀 Back](https://github.com/paigeroid/noscord.js/wiki/Events) </h1>