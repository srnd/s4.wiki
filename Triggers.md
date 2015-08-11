Triggers are used if a command isn't found. They're useful for displaying a help message if you detect a user is trying to do a command. Triggers are made of regexes and actions. A trigger's action is called when its regex is matched. Example:

```javascript
bot.addTrigger(/(hello|goodbye)/gi, function(message, matches, channel, username){
  bot.sendMessage("The matches for your message were: " + matches.join(" "));
  // This will trigger when the user says "hello" or "goodbye".
  // <someuser> Blah blah blah hello world something goodbye
  // <bot> The matches for your message were: hello goodbye
  // <someuser> hello
  // <bot> The matches for your message were: hello
});
```