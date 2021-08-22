# General
To connect client and server together we should be able to transfer information in some ordinary and understandable for server form, just like some speaking "rules". Those "rules" called API (_from nerd_ application programming interface). API gives special format for each command/query/response which is quite understandable on both sides.

**For example**: if client need to open some door - _open_ command will be used. But to make server _understand_ "open" command, client will send "OPEN:1" string. Now, what that means:
- "OPEN" - well, just open something
- ":" - this is actual separator for commands and arguments for command.
- "1" - this means side according to player position: 1 - up, 2 - down, 3 - left, 4 - right.
So, in this case, we want open something, that placed in the top cell according to player.  
  
Right now we have strong understanding, that each query string contains _command_ (_e.g._ "OPEN"), **separator** (_e.g._ ":", and **arguments** (_e.g._ "1"). That's all, what you need to know. Below you will find list of the API queries, that client or server can send.

## Some addition information
### SIDE
Means number from 1 to 4, where 1 - UP, 2 - DOWN, 3 - LEFT, 4 - RIGHT. Easy way to send just one number in query.  
**Example**: "OPEN:1", "KICK:3" (Kick someone according to your position)

### x,y
If you see x and y in query - that means, obviously, position of something. Sometimes it can be object, sometimes - player.  
**Example**: "POS:PLAYER:X:Y" (Move selected player to position x,y)

### PLAYER
Means player id. Each time player will connect to your server - he will automatically receive it's own ID. So this is just player number, nothing special.  
**Example**: "POS:PLAYER:X:Y" (Move selected player to position x,y)

## Server API calls
### KICK
**Usage**: "KICK:1", "KICK:4"  
**Arguments**: "KICK:SIDE"  
**Response to all**: "IPLACE:X:Y:ID|POS:PLAYER:X:Y|"  
**Response to player**: "HEALTH:NUMBER|"

When you want to give melee damage to other player or construction, you need send this call. Server will calculate player position according to your position. For example: if you send "KICK:1" - server will try to kick player who placed 1 cell upper to you.

### PUSH  
**Usage**: "PUSH:1", "PUSH:4"  
**Arguments**: "PUSH:SIDE"  
**Response to all**: "POS:PLAYER:X:Y|"  

Just push player or object according to your position.