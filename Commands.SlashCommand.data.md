data for the slash command when it is ran<br>
the data is always the last thing in the arguments for the command<br>
type: `Function`<br><br>
```js
commands.create("example1", "example desc", (ctx) => {
    // do stuff
});


commands.create({ name: "example2", desc: "example desc" }, (ctx) => {
    // do stuff
});
```

### [source](https://github.com/paigeroid/noscord.js/blob/main/src/Services/CommandService/custard/SlashCommand.js)


<br> <h1> [🢀 Back](https://github.com/paigeroid/noscord.js/wiki/Commands.SlashCommand) </h1>