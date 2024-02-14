<table>
<tr><td>

service class for channel related methods

if you're looking for specific channel types look to the [Channel Types Guide](https://github.com/paishee/wiki/Channel-Types-Guide)
</td><td> 

`AeplSubClass`

</td><td>

- [src / Services / ChannelService](https://github.com/paishee/noscord.js/tree/main/src/Services/ChannelService)
- [src / Services / TypeService / types / BaseChannel](https://github.com/paishee/noscord.js/tree/main/src/Services/TypeService/types/BaseChannel)
- [src / Services / TypeService / types / Category](https://github.com/paishee/noscord.js/tree/main/src/Services/TypeService/types/Category)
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

</td></tr>
</table>


<table>

[comment]: <> ( top row )

<tr><th>
<h3>  Methods  </h3>
</th><th>
<h3>  Classes  </h3>
</th></tr>



[comment]: <> ( 1st row )


<tr><td>

[comment]: <> (Method)
[🛈](https://github.com/paishee/noscord.js/wiki/AttachmentService.create()) create()
</td><td>

[comment]: <> (Class)
[🛈](https://github.com/paishee/noscord.js/wiki/Attachment) Attachment
</td></tr>


[comment]: <> ( 2nd row )


<tr><td>

[comment]: <> (Method)
[🛈](https://github.com/paishee/noscord.js/wiki/AttachmentService.resize()) resize()
</td><td>

[comment]: <> (Class)
</td></tr>


[comment]: <> ( 3rd row )


<tr><td>

[comment]: <> (Method)
[🛈](https://github.com/paishee/noscord.js/wiki/AttachmentService.circlify()) circlify()
</td><td>

[comment]: <> (Class)
</td></tr>


[comment]: <> ( 4th row )


<tr><td>

[comment]: <> (Method)
[🛈](https://github.com/paishee/noscord.js/wiki/AttachmentService.blow()) blow()
</td><td>

[comment]: <> (Class)
</td></tr>



</table>

<br> <h1> [🢀 Back](https://github.com/paigeroid/noscord.js/wiki/Client) </h1>