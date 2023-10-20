# [noscord.JS Docs](https://youtu.be/dQw4w9WgXcQ)
a hub for noscord.JS development information, most things will appear here.. eventually

### Installation
```console
npm i noscord.js
```
```console
npm i paigeroid/noscord.js
```

<br>

| | | | | |
| - | - | - | - | - |
| <b> [🛈](https://github.com/paigeroid/noscord.js/wiki/Client) Client </b> | <b> [🛈](https://github.com/paigeroid/noscord.js/wiki/Events) Events </b> | <b> [🛈](https://github.com/paigeroid/noscord.js/wiki/Users) Users </b> | <b> [🛈](https://github.com/paigeroid/noscord.js/wiki/Messages) Messages </b> | <b> [🛈](https://github.com/paigeroid/noscord.js/wiki/Guilds) Guilds </b> |
| <b> [🛈](https://github.com/paigeroid/noscord.js/wiki/Channels) Channels </b> | <b> [🛈](https://github.com/paigeroid/noscord.js/wiki/Permissions) Permissions </b> | <b> [🛈](https://github.com/paigeroid/noscord.js/wiki/Roles) Roles </b> | <b> [🛈](https://github.com/paigeroid/noscord.js/wiki/Attachments) Attachments </b> | <b> [🛈](https://github.com/paigeroid/noscord.js/wiki/Components) Components </b> |
| <b> [🛈](https://github.com/paigeroid/noscord.js/wiki/App) App </b> | <b> [🛈](https://github.com/paigeroid/noscord.js/wiki/Voice) Voice </b> | <b> [🛈](https://github.com/paigeroid/noscord.js/wiki/Types) Types </b> | <b> [🛈](https://github.com/paigeroid/noscord.js/wiki/Errors) Errors </b> | <b> [🛈](https://github.com/paigeroid/noscord.js/wiki/Addons) Addons </b> |
| <b> [🛈](https://github.com/paigeroid/noscord.js/wiki/Commands) Commands </b> |
| | | | | |

<br>

```js
const { Client } = require('noscord.js');
const client = new Client(/* stuff */);



// runs when the bot logs in
client.on("ready", (ctx) => {
    console.log(`logged in as ${ctx.user.username}`);
});



// imports stuff
client.import(
    { com: "commands", comp: "components", att: "attachments" },
    [ "channels", "users", "events", "app" ]
);



// creates a new event called pingCmd
let event = events.create();
client.events.push("pingCmd", event);



// creates a listener for the pingCmd event
client.on("pingCmd", async (ctx, cmd) => {
    let channel = await channels.get("channel id");
    channel.send(`${cmd.name} command ran by ${ctx.author} in guild ${ctx.guild.name} (${ctx.guild.id})`);
});



// creates a ping command
com.create("ping", "replies with pong", (ctx, cmd) => {
    let timestamp = new app.Timestamp();


    let embed = new comp.Embed({
        description: "# Pong!",
        timestamp: timestamp.embed,
        color: app.colors.blurple,
        footer: `latency: ${Date.now() - ctx.timestamps.created}ms`
    });

    
    ctx.reply({ embeds: [embed] });
    event.fire(ctx, cmd);
});



// options for the avatar command
let options = [{
    name: "user",
    description: "user to get the avatar of",
    type: "user",
    required: false
}];



// avatar command
com.create("avatar", "sends a users' avatar", options, async (ctx, cmd) => {
    let user;


    if (cmd.args[0]) user = await users.get(cmd.args[0].value);
    else user = ctx.author;


    let { png } = await users.avatar(user, { width: 100, height: 100 });
    let circle = await att.circlify(png);


    ctx.reply({ files: [circle] });
});



// logs into the bot
client.login(token);
```