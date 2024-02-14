creates a new template event<br>
type: `Function`<br><br>
```js
let event = events.create();
client.events.push("name", event);


client.on("name", (a, b) => {
    console.log(a, b); // 1 2
});


event.fire(1, 2);
```

### [source](https://github.com/paigeroid/noscord.js/blob/main/src/Services/EventService/index.js)

<br> <h1> [🢀 Back](https://github.com/paigeroid/noscord.js/wiki/Events) </h1>