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

### OBJECT
Means char, which will be placed to map and redraw part of client's map  
**Example**: "CHG:X:Y:OBJECT" (Let's be little more detailed here. CHG:53:68:# - place _wall_ (#) at 53 position by _x_ and 68 by _y_)
## Server API calls
### KICK
**Usage**: "KICK:1", "KICK:4"  
**Arguments**: "KICK:SIDE"  
**Response to all**: "IPLACE:X:Y:ID|POS:PLAYER:X:Y|"  
**Response to player**: "HEALTH:NUMBER|"

When you want to give melee damage to other player or construction, you need send this call. Server will calculate player position according to your position. For example: if you send "KICK:1" - server will try to kick player who placed 1 cell upper to you.  
If there's nothing to kick - nothing will be returned.

### PUSH  
**Usage**: "PUSH:1", "PUSH:4"  
**Arguments**: "PUSH:SIDE"  
**Response to all**: "POS:PLAYER:X:Y|"  

Just push player or object according to your position.

### UP, DOWN, LEFT, RIGHT
**Usage**: "UP", "DOWN", "LEFT", "RIGHT"  
**Arguments**: _nothing_  
**Response to all**: "POS:PLAYER:X:Y|"  

Move your player in selected direction. If you cannot move in that way - nothing will be send as answer.  

### OPEN, CLOSE
**Usage**: "OPEN:1", "CLOSE:2"  
**Arguments**: "OPEN:SIDE", "CLOSE:SIDE|"  
**Response to all**: "CHG:X:Y:OBJECT|"   

Open/close something according to position of the player.  

### SAY
**Usage**: "SAY:Hello, guys!"  
**Arguments**:  "SAY:MESSAGE"  
**Response to all**: "SAY:PLAYERNAME:MESSAGE|"  

Simple query, which will send everyone your message. Server accepts only message argument (actual text), and sends back your name and message, which will appear in chat window.  

### PICK
**Usage**: "PICK:1"  
**Arguments**: "PICK:SIDE"  
**Response to player**: "PITEM:ID|"  
**Response to all**: "ICLEAR:X:Y:ID|"  

This query will try to get item from selected position and put it to player's inventory. If in selected direction nothing placed - no server answer will be provided.

### DROP
**Usage**: "DROP:1:1"  
**Arguments**: "DROP:ID:SIDE"  
**Response to player**: "DITEM:ID|"  
**Response to all**: "IPLACE:X:Y:ID|"  

Here we are trying to drop item from our inventory to selected side. If no such item in our inventory - server will have nothing to response.

### NAME
**Usage**: "NAME:Nagibator_228"  
**Arguments**: "NAME:TEXT"  
**Response to player**: _nothing_  
**Response to all**: _nothing_  

This query will just set your player's name for server. Will be used during chatting.