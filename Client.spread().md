method that spreads out data over another directory if you want to have commands in a separate folder<br>

arguments:
- directory `String`
- ?data `Array`: data you want to spread (just spreads client if none is given)
- ?ignore `Array`: files to ignore (automatically contains index.js and index.ts)
- ?action `Function` what it does with the data

<br>

```js
// index.js

const { token } = require('./config.json');
const { Client } = require('noscord.js');
const client = new Client({ /* your stuff here */ });


client.on("ready", (ctx) => {
    console.log(`logged in as ${ctx.user.username}`);
});


client.spread("commands", [client, "test"]);


client.login(token);
```

<br>

```js
// commands/ping.js

module.exports = (client, thing) => {

        console.log(thing); // "test"
	

	client.import("commands", "app", "components");
	commands.create("ping", "replies with pong", (ctx) => {
		let timestamp = new Timestamp();

		let embed = new Embed({
			description: "# Pong!",
			timestamp: timestamp.embed,
			color: app.colors.blurple,
			footer: `latency: ${timestamp.latency(ctx)}ms`
		});

		ctx.reply({ embeds: [embed] });
	});
	
}
```

<br> <h1> [🢀 Back](https://github.com/paigeroid/noscord.js/wiki/Client) </h1>