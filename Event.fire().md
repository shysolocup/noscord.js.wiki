fires off the event and runs all listener functions<br>
type: `Function`<br><br>
```js
event.listen( (a, b) => {
    console.log(a, b); // c d
});

event.fire("c", "d");
```

### [source](https://github.com/paigeroid/noscord.js/blob/main/src/Services/EventService/Event.js)

<br> <h1> [🢀 Back](https://github.com/paigeroid/noscord.js/wiki/Events.Event) </h1>