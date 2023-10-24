imports services dynamically<br>
type: `Function`<br><br>
it has a pretty convenient syntax where you can mix and match arrays and objects to change the names<br>
import automatically defines the services you import under the name you set, if none are given it defaults to their nicknames<br><br>
```js
// normal arguments
client.import("users", "channels", "commands");

// array
client.import(["users", "channels", "commands"]);

// normal arguments and object
client.import("users", "channels", { cmd: "commands" });

// array and object
client.import(["users", "channels"], { cmd: "commands" });
```

### [source](https://github.com/paigeroid/noscord.js/blob/main/src/Client/custard/import.js)


<br> <h1> [🢀 Back](https://github.com/paigeroid/noscord.js/wiki/Client) </h1>