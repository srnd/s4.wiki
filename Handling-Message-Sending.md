The only non-s4 specific file is `bot.js`. That file includes a `Bot` class which you can use for things other than Slack, just make sure to set the `sendMessage` callback. Here's an example:

```javascript
bot.on('sendMessage', function(message, channel){
  // The bot includes multi-channel support.
  // You don't have to use it if you really want to.
  someOtherService.sendMessage(message, channel);
});
```