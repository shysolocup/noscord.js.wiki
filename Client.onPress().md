listens and responds to button press events<br>
type: `Function`<br><br>
arguments: 
- ?id `String`: optional button id
- action `Function`
<br><br>

```js
client.onPress( (ctx) => {
    ctx.reply("you pressed any button!");
});


client.onPress("true", (ctx) => {
    ctx.reply("you pressed the true button!");
});


client.onPress("false", (ctx) => {
    ctx.reply("you pressed the false button!");
});
```

### [source](https://github.com/paigeroid/noscord.js/blob/main/src/Client/custard/onPress.js)

<br> <h1> [🢀 Back](https://github.com/paigeroid/noscord.js/wiki/Client) </h1>