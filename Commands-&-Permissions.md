## Commands
List of available commands:

#### /codebots create_bot
- Creates a new bot and gives you the item to place it
- Required permission: `codebots.command.bot.create (default: OP)`

#### /codebots sel
- Select a bot that you are currently looking at
- Required permission: `codebots.command.select (default: OP)`

#### /codebots stop
- Stops the currently selected bot
- Required permission: `codebots.command.stop (default: OP)`

#### /codebots tp
- Teleports the currently selected bot to your location
- Required permission: `codebots.command.teleport (default: OP)`

#### /codebots rotate <direction>
- Rotates the currently selected bot to a specified direction
- Direction can be: `north`, `east`, `south`, `west`
- Required permission: `codebots.command.start (default: OP)`

#### /codebots inv
- Opens an inventory of the currently selected bot
- Required permission: `codebots.command.inventory (default: OP)`

#### /codebots create_monitor <size>
- Creates a new monitor and gives you the item to place it
- Valid arguments for size: `2x1`, `3x2`, `4x3`
- Required permission: `codebots.command.monitor.create (default: OP)`

#### /codebots create_transmitter
- Get a redstone transmitter item
- Required permission: `codebots.command.transmitter.create (default: OP)`

#### /codebots delete
- Deletes a currently selected bot
- Required permission: `codebots.command.delete (default: OP)`

#### /codebots reload
- Reloads config, stops bots and reloads all programs
- Required permission: `codebots.command.reload (default: OP)`

## Permissions
All command related permissions are provided next to their command above. Other permissions are:
- `codebots.bot.openany` (default: OP) - Allows players to interact with all bots regardless of the ownership