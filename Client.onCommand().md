method that responds to command ran events<br>
only responds to the bot's commands unfortunately<br><br>
arguments: 
- ?name `String`: optional command name
- action `Function`
<br><br>

```js
client.onCommand( (ctx) => {
    ctx.reply("hi! this responds to all commands!");
});


client.onCommand("ping", (ctx) => {
    ctx.reply("pong!");
});
```


<br> <h1> [🢀 Back](https://github.com/paigeroid/noscord.js/wiki/Client) </h1>