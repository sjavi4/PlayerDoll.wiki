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

***

### Doll ShortCut

Open menu GUI using `sneak` and `right-click` with <b>empty hand</b> (same as /doll menu) towards Doll

### Doll inventories
   * An alternative way to manipulate Doll inventory (`/doll inv`). It is not a direct modification. Detailed usages belows
   * <b>Actual Doll inventory</b> can be aceessed from the above GUI, by clicking the top right item. Items can be put and take directly
   * Doll's ender chest (`/doll echest`). Items can be put and take directly

Put items to Doll : Drop item and let Doll pick up

Take items from Doll : Command Drop or perform actions through Doll inventory GUI


Similar to vanilla player backpack shortcuts
```
Left Click slots in hotbar -> Set handheld slot to target slot
Right Click slots in hotbar -> Set handheld slot and perform <use> command (not placing block)
Q (Shift + Q) -> Perform Drop (Drop stack) command on target slot
F -> Swap between target slot and offhand slot
Shift Click slots -> Move hotbar/backpack slot to merge or put to the last empty backpack/hotbar slot (if avaliable)
Number keys -> Move / Swap target slot to the corresponding number key slot in hotbar
```

***

## Convert Player

Convert Player is a feature can be set from config `convert-player`.
- Player will be convert to modified entity when connected to server
- Converted Player has the ability to perform doll commands to self
  * attack, use, swapHands, drop, dropStack, lookat
- When enabled, some commands will suggest `_` as self indication

### Notes

If enabled, Server Reload command is not recommanded.<br>
Converted players will be kicked from the server.
