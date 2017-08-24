`'console'` is a NetherrackJS event that is emitted every time something is logged to the console.

**Never use `'console'` unfiltered.** Always check if the logged line contains certain characters you want your program to react to. If you send a command to the server for every logged line, **you will create an infinite loop**.

### Example
    netherrack.event.on('console', function(msg) {
      if (msg.indexOf("foo") > -1) {
        netherrack.send("/say bar");
      }
    });

will print `bar` to the chat every time the logged line contains `foo`.

    netherrack.event.on('console', function() {
      netherrack.send("/say nice log");
    });

will result in an infinite loop. When the server is started, some loading data will be logged to the console, and the program will respond with `nice log`. However, `nice log` will also be logged to the console, resulting in an infinite loop.
