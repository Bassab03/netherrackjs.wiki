# NetherrackJS Docs

## Functions

### send()
Sends a command to the server.

**Parameters**

* `command`

The command to send.

**Example**

    netherrack.send("/say foo")

## Events

### 'console'
Emitted whenever something is output to the console.

**Arguments**

* `message`

The message that was output.

**Example**

    netherrack.event.on('console', function(msg) {
        if (msg.indexOf("foo") > -1) {
            console.log("bar"); // Logs "bar" to the console whenever a message contains "foo"
        }
    });
