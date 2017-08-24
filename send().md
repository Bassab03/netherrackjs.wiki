`send()` is a NetherrackJS function that allows you to send commands to the Minecraft server.

If you enter an invalid command, the following error will be shown in the console:  
`[Server thread/INFO]: Unknown command. Try /help for a list of commands`

### Example
    netherrack.send("/say This should work")

will return `[Server] This should work` because `/say` is a valid command.

    netherrack.send("This shouldn't work")

will return `Unknown command. Try /help for a list of commands` because there is no preceding command.

### History
Prior to the initial release (v1.0), `send()` was known as `sendCommand()`.