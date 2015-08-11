Call `processMessage(message, channel, username)` when receiving messages. Example:

```javascript
someOtherService.onMessage(function(message, channel){
  // If your service doesn't have channels, set the channel to an empty string.
  bot.processMessage(message.text, message.channel, message.user.username);
});
```