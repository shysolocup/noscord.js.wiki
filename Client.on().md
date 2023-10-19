method that responds to events<br>
arguments: 
- event `String`
- action `Function`
<br><br>

```js
client.on("ready", (ctx) => {
    console.log(`logged in as ${ctx.user.username}`);
});


client.on("send", (ctx) => {
    ctx.reply(`hi ${ctx.author.mention}! I noticed that you sent a message!`);
});
```


<br> <h1> [⬅ Back](https://github.com/paigeroid/noscord.js/wiki/Client) </h1>