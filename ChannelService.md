<table>
<tr><td>

service class for channel related methods

if you're looking for specific channel types look to the [Channel Types Guide](https://github.com/paishee/wiki/Channel-Types-Guide)
</td><td> 

`AeplSubClass`

</td><td>

- [src / Services / ChannelService](https://github.com/paishee/noscord.js/tree/main/src/Services/ChannelService)
- [src / Client / index.js](https://github.com/paishee/noscord.js/blob/main/src/Client/index.js)

</td></tr>

</table>

<table>

<tr><td> JS </td></tr>
<tr><td>

```js
const { Client } = require('noscord.js');                
const client = new Client();

client.import("channels");

client.on("ready", async () => {
    let channel = await channels.get("put your id here");

    channel.send("example");
});
```

</td><td>

# [[ + ]](https://github.com/paishee/noscord.js/wiki/ChannelService-Elements)

</td></tr>
</table>


<table>

[comment]: <> ( top row )

<tr><th>
<h3>  Methods  </h3>
</th><th>
<h3>  Internals  </h3>
</th></tr>



[comment]: <> ( 1st row )


<tr><td>

[comment]: <> (Method)
[🛈](https://github.com/paishee/noscord.js/wiki/ChannelService.categories()) categories()
</td><td>

[comment]: <> (internal)
[🛈](https://github.com/paishee/noscord.js/wiki/ChannelService.typer()) typer()
</td></tr>


[comment]: <> ( 2nd row )


<tr><td>

[comment]: <> (Method)
[🛈](https://github.com/paishee/noscord.js/wiki/ChannelService.categoryCount()) categoryCount()
</td><td>


[comment]: <> ( 3rd row )


<tr><td>

[comment]: <> (Method)
[🛈](https://github.com/paishee/noscord.js/wiki/ChannelService.count()) count()
</td><td>


[comment]: <> ( 4th row )


<tr><td>

[comment]: <> (Method)
[🛈](https://github.com/paishee/noscord.js/wiki/ChannelService.delete()) delete()
</td><td>


[comment]: <> ( 5th row )


<tr><td>

[comment]: <> (Method)
[🛈](https://github.com/paishee/noscord.js/wiki/ChannelService.dms()) dms()
</td><td>


[comment]: <> ( 6th row )


<tr><td>

[comment]: <> (Method)
[🛈](https://github.com/paishee/noscord.js/wiki/ChannelService.edit()) edit()
</td><td>


[comment]: <> ( 7th row )


<tr><td>

[comment]: <> (Method)
[🛈](https://github.com/paishee/noscord.js/wiki/ChannelService.get()) get()
</td><td>


[comment]: <> ( 8th row )


<tr><td>

[comment]: <> (Method)
[🛈](https://github.com/paishee/noscord.js/wiki/ChannelService.has()) has()
</td><td>


[comment]: <> ( 9th row )


<tr><td>

[comment]: <> (Method)
[🛈](https://github.com/paishee/noscord.js/wiki/ChannelService.list()) list()
</td><td>


[comment]: <> ( 10th row )


<tr><td>

[comment]: <> (Method)
[🛈](https://github.com/paishee/noscord.js/wiki/ChannelService.text()) text()
</td><td>


[comment]: <> ( 11th row )


<tr><td>

[comment]: <> (Method)
[🛈](https://github.com/paishee/noscord.js/wiki/ChannelService.textCount()) textCount()
</td><td>


[comment]: <> ( 12th row )


<tr><td>

[comment]: <> (Method)
[🛈](https://github.com/paishee/noscord.js/wiki/ChannelService.threadCount()) threadCount()
</td><td>


[comment]: <> ( 13th row )


<tr><td>

[comment]: <> (Method)
[🛈](https://github.com/paishee/noscord.js/wiki/ChannelService.threads()) threads()
</td><td>


[comment]: <> ( 14th row )


<tr><td>

[comment]: <> (Method)
[🛈](https://github.com/paishee/noscord.js/wiki/ChannelService.url()) url()
</td><td>


[comment]: <> ( 15th row )


<tr><td>

[comment]: <> (Method)
[🛈](https://github.com/paishee/noscord.js/wiki/ChannelService.voice()) voice()
</td><td>


[comment]: <> ( 16th row )


<tr><td>

[comment]: <> (Method)
[🛈](https://github.com/paishee/noscord.js/wiki/ChannelService.voiceCount()) voiceCount()
</td><td>


</table>

<br> <h1> [🢀 Back](https://github.com/paigeroid/noscord.js/wiki/Client) </h1>