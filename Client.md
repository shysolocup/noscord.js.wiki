# Part 1: importing and initating
The Client is the hub for bot development. It includes most of the essential features you'll need for development
```js
// imports the client
const { Client } = require('noscord.js');


// creates a new client instance
const client = new Client({ intents: /* intents would go here */ });
```
<br>

the Client class is initiated pretty much the exact same as the Discord.JS Client

<br><br>


# Part 2: logging in
the way you log into your bot is using what's called a bot token<br>
to get your token you have to go to https://discord.com/developers/applications and create a new application<br>
once you've done this go into your new application and click on the section about bots<br>
once you're there it should automatically create your application and you should be able to get your token<br><br>

once you have your token you can put it wherever you like and log in using client.login
```js
const { Client } = require('noscord.js');
const client = new Client({ intents: /* intents would go here */ });


const token = "your token here";


client.login(token);
```

<br><br>


# Part 3: listening to events
noscord.js uses a combination of Discord.JS' events as well as custom events so seasoned users will be able to use events already in Discord.JS<br>
just like Discord.JS you can use client.on to listen to events<br><br>

in this example when the bot logs in it prints "logged in as (your bots username here)" to the console
```js
const { Client } = require('noscord.js');
const client = new Client({ intents: /* intents would go here */ });


const token = "your token here";


client.on("ready", (ctx) => {
    console.log(`logged in as ${ctx.user.username}`);
});


client.login(token);
```