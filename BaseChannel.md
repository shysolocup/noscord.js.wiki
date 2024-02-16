<table>
<tr><td>

base channel type that most of the other channels extend from<br>

events are stored in [Client.events](https://github.com/paishee/noscord.js/wiki/Client.events)

<br>
</td><td> 

`AeplSubClass`

</td><td>

- [src / Services / TypeService / types / BaseChannel](https://github.com/paishee/noscord.js/tree/main/src/Services/TypeService/types/BaseChannel)

</td></tr>

</table>

<table><tr>
<td>

```js
BaseChannel {
    id: String,
    name: String,
    nsfw: Boolean,
    type: Number,
    viewable: Boolean,
    deletable: Boolean,
    category: Category,
    categoryId: String,
    guild: Guild,
    guildId: String,
    url: String,
    mention: String,
    timestamps: {
        created: Timestamp
    },
    flags: ChannelFlagsBitField,
    partial: Boolean

}
```

</td>
</tr></table>


<br> <h1> [🢀 Back](https://github.com/paishee/noscord.js/wiki/Types) </h1>