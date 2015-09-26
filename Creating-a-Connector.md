Connectors are classes that have 2 functions, `sendMessage` and `handleMessage`.

```javascript
function SampleConnector(bot, token){
  this.sendMessage = function(message, chat){
    console.log("A message was sent to " + chat + ": \"" + message + "\"");
  };

  this.handleMessage = function(){
    // sends a dummy message to the bot for processing
    setTimeout(function(){
      bot.processMessage("This is a sample message", "420", "somebody", {});
    }, 5000);
  };
};

module.exports = SampleConnector;
```

`// TODO document these`