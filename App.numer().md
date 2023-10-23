creates a formatted number<br>
arguments:
- number `Number`
- settings `Object`

<br>

```js
app.numer(2500); // "2,500"

app.numer(2500, { roundTo: 1 }); // "2,500.0"
app.numer(2500, { roundTo: 2 }); // "2,500.00"

app.numer(2500, { currency: "$" }); // "$2,500"
```

### [source](https://github.com/paigeroid/noscord.js/blob/main/src/Services/AppService/custard/numer.js)

<br> <h1> [🢀 Back](https://github.com/paigeroid/noscord.js/wiki/App) </h1>