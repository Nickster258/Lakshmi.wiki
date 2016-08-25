# Basic Commands

The basic commands are simple. These basic commands simply return statements as written out in [commands.txt](https://github.com/Nickster258/nick_bot/blob/master/src/main/resources/commands.txt). The comma splits said statements into multiple messages.

Basic commands are static, do not call for any external methods, and just returns a string(s).

# Complex Commands

The complex commands are a little more complex, obviously.

## Non-operator Commands

### Urban

``urban (word)` uses an API provided by [Mashape](https://market.mashape.com/community/urban-dictionary)

This command uses CommandParser to fetch the post command and then calls the API to fetch the definition of the word.

If there is no word provided, a simple notification to include a word will be sent to the user.

### Define

``define (word)` uses an API provided by [Merrian-Webster](http://dictionaryapi.com/)

This command uses CommandParser to fetch the post command and then calls the API to fetch the definition of the word.

If there is no word provided, a simple notification to include a word will be sent to the user.

### Staff

``staff (message)` uses the [Slack incoming-webhook API](https://api.slack.com/incoming-webhooks)

This command uses CommandParser to fetch the raw post command and then sends the message to a channel in the Staff slack chat.

If there is no message provided, a simple notification to include a message will be sent to the user.

### Status

``status (server name)` uses the extremely basic [Status API](http://status.openredstone.org) for ORE.

This command uses CommandParser to fetch the post command and then calls the API for the status of the server.

If there is no server provided, a simple notification to include a server will be sent to the user.

### UUID

``uuid (name)` uses the [Mojang API](http://wiki.vg/Mojang_API)

This command uses CommandParser to fetch the post command and then calls the API for the UUID of the player.

If there is no name provided, the command uses the sender instead and fetches the UUID of the sender.

### History

``history (name)` uses the [Mojang API](http://wiki.vg/Mojang_API)

This command uses CommandParser to fetch the post command and then calls the API for the UUID of the player. Next it takes the UUID and fetches the history.

If there is no name provided, the command uses the sender instead and fetches the history of the sender.

### Calc

``calc (expression)` uses a great expression evaluator provided by [uklimaschewski](https://github.com/uklimaschewski/EvalEx)

This command uses CommandParser to fetch the post command and then calls the evaluator to evaluate the expression.

If there is no expression provided, a simple notification to include an expression will be sent to the user.

For more information on the types of expression, visit the [README.md of EvalEx](https://github.com/uklimaschewski/EvalEx/blob/master/README.md).

## Operator commands

### Sudo*

``sudo` Allows an operator of the bot to send raw messages as the bot.

### Reload*

``reload` Reloads the bot by disconnecting it, stopping the Timeout thread, reloading operators, reloading commands, starts the Timeout thread, then reconnects the bot.
 
### Quit*

``quit` Simply disconnects the bot and shuts it down.

# Hidden(?)

If you PM the bot with a link, it will shorten it. :D