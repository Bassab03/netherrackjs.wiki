### 'Knock knock' bot
A simple bot that tells you the 'knock knock' joke.

**Note**: This bot does not keep track of how far you have progressed into the joke. If you start by saying `who's there`, the bot will respond with `Boo`.

    netherrack.event.on('chat', function(message) {
      message = message.toLowerCase();
      if (message.indexOf("tell me a joke") > -1) {
        netherrack.send("/say Knock knock");
      } else if (message.indexOf("who's there") > -1) {
        netherrack.send("/say Boo")
      } else if (message.indexOf("boo who") > -1) {
        netherrack.send("/say Hey, don't cry, it's alright!")
      }
    });

### Welcome message bot
A simple bot that welcomes users who join the server.

    netherrack.event.on('join', function(player) {
      netherrack.send("/say Welcome, " + player + "!");
    });

### Automatic server restart
A simple event listener that restarts the server when it is closed with `/stop`.

**Note**: If you use this code, the only way to stop the server without it restarting is by stopping your `.js` file in the command line (with `Ctrl+C` on Windows), so use it with caution.

    netherrack.event.on('stop', function() {
      netherrack.respawn();
    });
