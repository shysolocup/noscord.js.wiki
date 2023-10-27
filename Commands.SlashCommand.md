slash command builder type that formats all the command info<br>
type: `AeplSubClass`<br>

arguments:
- info
- data

<br>

```js
new commands.SlashCommand(info, data);
```

### [source](https://github.com/paigeroid/noscord.js/blob/main/src/Services/CommandService/custard/SlashCommand.js)

<br>

```js
{
    name: String,
    description: String,
    options: Array,
    cooldown: CooldownHandle,
    nsfw: Boolean,

    data: Function
}
```

<br> <h1> [🢀 Back](https://github.com/paigeroid/noscord.js/wiki/Commands) </h1>