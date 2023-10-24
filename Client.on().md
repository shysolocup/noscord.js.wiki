listens and responds to events<br>
type: `Function`<br><br>
arguments: 
- event/events `String/Array`
- action `Function`
<br><br>

```js
client.on("ready", (ctx) => {
    console.log(`logged in as ${ctx.user.username}`);
});


client.on("send", (ctx) => {
    ctx.reply(`hi ${ctx.author.mention}! I noticed that you sent a message!`);
});


client.on(["delete", "edit"], (ctx) => {
    ctx.channel.send(`hi ${ctx.author.mention}! I noticed that your message got edited or deleted!`)
});
```

### [source](https://github.com/paigeroid/noscord.js/blob/main/src/Client/custard/on.js)

<br> <h1> [🢀 Back](https://github.com/paigeroid/noscord.js/wiki/Client) </h1>