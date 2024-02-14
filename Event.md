<table>
<tr><td>

class for events

if you're looking for specific channel types look to the [Channel Types Guide](https://github.com/paishee/wiki/noscord.js/Channel-Types-Guide)
</td><td> 

`AeplSubClass`

</td><td>

- [src / Services / EventService / Event.js ](https://github.com/paishee/noscord.js/tree/main/src/Services/EventService/Event.js)
- [src / Client / index.js](https://github.com/paishee/noscord.js/blob/main/src/Client/index.js)

</td></tr>

</table>

<table>

<tr><td> JS </td></tr>
<tr><td>

```js
const { Client } = require('noscord.js');                
const client = new Client();

client.import("events");

let event = new events.Event();
client.events.push("example", event);


client.on("example", (a, b) => {
    console.log(a, b); // 1 2
});


event.fire(1, 2);
```

</td></tr>
</table>

<table>

[comment]: <> ( top row )

<tr><th>
<h3>  Properties  </h3>
</th><th>
<h3>  Methods  </h3>
</th></tr>



[comment]: <> ( 1st row )


<tr><td>

[comment]: <> (Property)
[🛈](https://github.com/paishee/noscord.js/wiki/Event.listeners) listeners
</td><td>

[comment]: <> (Method)
[🛈](https://github.com/paishee/noscord.js/wiki/Event.listen()) listen()
</td></tr>


[comment]: <> ( 2nd row )


<tr><td>

[comment]: <> (Property)
</td><td>

[comment]: <> (Method)
[🛈](https://github.com/paishee/noscord.js/wiki/Event.fire()) fire()
</td></tr>



</table>

<br> <h1> [🢀 Back](https://github.com/paishee/noscord.js/wiki/EventService) </h1>