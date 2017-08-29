## Functions

### respawn()
Respawns the server process.

**Example**

    netherrack.respawn(); // Respawns the server process

___

### send()
Sends a command to the server.

**Parameters**

* `command`

The command to send.

**Example**

    netherrack.send("/say foo"); // Prints "foo" to the chat

## Events

### 'chat'
Emitted whenever a player manually sends a message through the chat.

**Arguments**

* `message`

The message sent by the player.

* `author`

The player who sent the message.

**Example**

    netherrack.event.on('chat', function(message, author) {
      console.log("Message: " + message + ", author: " + author); // Logs the message and its author to the console
    });

___

### 'console'
Emitted whenever something is output to the console.

**Arguments**

* `message`

The message that was output.

**Example**

    netherrack.event.on('console', function(message) {
      if (message.indexOf("foo") > -1) {
        console.log("bar"); // Logs "bar" to the console whenever a message contains "foo"
      }
    });

___

### 'join'
Emitted whenever a player joins the server.

**Arguments**

* `player`

The player who joined.

**Example**

    netherrack.event.on('join', function(player) {
      netherrack.send("/say Welcome, " + player + "!"); // Welcomes the new player in the chat
    });

___

### 'reload'
Emitted whenever server data is reloaded with `/reload`.

**Example**

    netherrack.event.on('reload', function() {
      netherrack.send("/say The server data was reloaded!"); // Broadcasts to the chat that the server was reloaded
    });

___

### 'save'
Emitted whenever the world is saved (e.g. with `/save-all`)

**Example**

    netherrack.event.on('save', function() {
      netherrack.send("/say The world has been saved!"); // Broadcasts to the chat that the world was saved
    });

___

### 'start'
Emitted when the server has finished loading and can be accessed by players.

**Example**

    netherrack.event.on('start', function() {
      console.log("done") // Logs "done" to the console when the server has finished loading
    });

___

### 'stop'
Emitted when the server is stopped by `/stop`.

**Example**

    netherrack.event.on('stop', function() {
      netherrack.respawn(); // Respawns the server when it is stopped with /stop
    });

###
