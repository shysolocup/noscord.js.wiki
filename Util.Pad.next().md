goes to the next page<br>
type: `Function`<br><br>
arguments:
- by `Number`: defaults to 1
<br>

```js
let pad = new util.Pad(2, [ 
    "a", "b", // page 1
    "c", "d", // page 2
    "e", "f" // page 3
]);


pad.current; // [ "a", "b" ]

pad.next();

pad.current; // [ "c", "d" ]
```

### [source](https://github.com/paigeroid/noscord.js/blob/main/src/Services/UtilService/custard/Pad.js)


<br> <h1> [🢀 Back](https://github.com/paigeroid/noscord.js/wiki/Util.Pad) </h1>