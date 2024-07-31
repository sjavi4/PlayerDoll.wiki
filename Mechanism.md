## Doll Properties
- Doll have "-" prefix as identifier by default, can be removed / modified in Config
- Doll name has maximum 15 characters (obey player name rule)
- Doll are not gaining crafing recipes
- Doll are not count into sleeping percentage
- Doll are default to be surivial mode
- Doll quit the game immediate if died (obey gamerule keepinventory)
- Doll will not drop loot when Despawn by command
- Doll being Removed by command will execute the die process(obey gamerule `keepinventory`)
- Doll data & player data will be deleted when Remove
- Doll connect to server by Emulating a client.

## Convert Player

Convert Player is a feature can be set from config `convert-player`.
- Player will be convert to modified entity when connected to server
- Converted Player has the ability to perform doll commands to self
  * attack, use, swapHands, drop, dropStack, lookat
- When enabled, some commands will suggest `_` as self indication

### Notes

If enabled, Server Reload command is not recommanded.<br>
Converted players will be kicked from the server.
