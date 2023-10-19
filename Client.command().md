method that creates slash commands<br>
arguments: 
- name/data `String/Object`: first argument can either be the name or an object with data
- ?description `String`
- ?options `Array`
- ?nsfw `Boolean`
- action `Function`: it'll always grab the last argument as the action
<br>

returns:
- context: interaction for the command
- command: command info

<br><br>

```js
client.command("test1", "first test command", (ctx, cmd) => {
    ctx.reply("this is a test command!");
});


client.command({ name: "test2", desc: "second test command"}, (ctx, cmd) => {
    ctx.reply("this is a test command!");
});



let options = [{
    name: "user", 
    desc: "a user", 
    type: "user", 
    required: true 
}];



client.command("test3", "third test command", options, (ctx, cmd) => {
    let userId = cmd.args[0].value;

    ctx.reply(`Hi <@${userId}>!`);
});


client.command({ name: "test4", desc: "fourth test command", options: options }, (ctx, cmd) => {
    let userId = cmd.args[0].value;

    ctx.reply(`Hi <@${userId}>!`);
});
```


<br> <h1> [⬅ Back](https://github.com/paigeroid/noscord.js/wiki/Client) </h1>