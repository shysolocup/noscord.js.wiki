creates a new event<br><br>
```js
let event = new client.Event();
client.events.push("name", event);


client.on("name", (a, b) => {
    console.log(a, b); // 1 2
});


event.fire(1, 2);
```

<br> <h1> [🢀 Back](https://github.com/paigeroid/noscord.js/wiki/Client) </h1>