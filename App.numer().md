creates a formatted number<br>
arguments:
- number `Number`
- settings `Object`

<br>

```js
app.numer(2500); // "2,500"

app.numer(2500, { round: 2 }); // "2,500.00"

app.numer(2500, { currency: "$.." }); // "$2,500"

app.numer(2500, { currency: "..$" }); // "2,500$"
```

<br> <h1> [🢀 Back](https://github.com/paigeroid/noscord.js/wiki/App) </h1>