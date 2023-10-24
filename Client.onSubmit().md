listens and responds to selection submit events<br>
type: `Function`<br><br>
arguments: 
- ?id `String`: optional selection id
- action `Function`
<br><br>

```js
client.onSubmit( (ctx) => {
    ctx.reply("you submitted a selection!");
});


client.onSubmit("true", (ctx) => {
    ctx.reply("you selected true!");
});


client.onSubmit("false", (ctx) => {
    ctx.reply("you selected false!");
});
```

### [source](https://github.com/paigeroid/noscord.js/blob/main/src/Client/custard/onSubmit.js)

<br> <h1> [🢀 Back](https://github.com/paigeroid/noscord.js/wiki/Client) </h1>