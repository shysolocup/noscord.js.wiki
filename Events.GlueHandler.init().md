creates a new glue event<br>
type: `Function`<br><br>
arguments: 
- name `String/Array`: name/names of the event
- func `Function`: formatting it does when the event is ran
- glue `String`: Discord.JS event it's tied to
- ?term `Function`: if term is given it only fires off the event if it returns true
<br><br>

```js
module.exports = (handler) => { handler.init( // sets up the handler and initializes the glued event


    /*
        == NAME ==
            :: name of the event
            :: can be an array for multiple names or just a string
    */


    name = "event",


    /*
        == FUNC ==
            :: function that formats the event from discord.js types to noscord.js types
            :: IMPORTANT: should always return an array or else it'll break
    */


    func = async function () { /* put your stuff here */ }, 


    /*
        == GLUE ==
            :: glue is what discord.js event it's tied to
            :: when that event is fired it'll then fire the glued noscord.js event
    */


    glue = "ready"


    /*
        == TERM ==
            :: term is optional it's mostly for if you want to specifically stop it from firing if a requirement is not met
            :: when the event is firing it'll check if this exists and if it is true or not
            :: also can be async if you want it to it's awaited in the init function
    */


    term = function () { /* put your stuff here */ }
)}
```

### [source](https://github.com/paigeroid/noscord.js/blob/main/src/Services/EventService/glue/custard/init.js)

<br> <h1> [🢀 Back](https://github.com/paigeroid/noscord.js/wiki/Events.GlueHandler) </h1>