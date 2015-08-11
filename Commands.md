You can add commands to the bot, we already have a ton of StudentRND-related commands in `commands.js`. Commands are passed several arguments:

- `message` - the message that was sent
- `args` - an array of arguments that the command took
- `channel` - the channel the message was sent from
- `username` - username of the user who sent it

Example:

```javascript
bot.addCommand("echo", "Echo your text", function(message, args, channel, username){
  // sendMessage calls the function we used earlier.
  bot.sendMessage(username + " said " + args.join(" "), channel);
  // This command would echo the user's text.
  // <someuser> echo Hello
  // <bot> someuser said Hello
});
```

![](http://puu.sh/h1x4I/40a041c3f9.png)