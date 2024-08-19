There are 2 sets of system, **Command permission**, and **Doll Access**.

Setting the **permission node** would allow player to perform the command, but still being restricted by **Doll Access**.

**Doll Access** must be either the `owner of Doll`, being `Gset / Pset (sharing access)`, or `bypassed by dollmanage command (OP command)`.

Player with permission and being **Gset / Pset**, says Admin Flag (all access), can perform specific command to the Doll.

***
## Permissions

Permissions can be assigned by Permission Plugins.<br>
Otherwise, most actions are OP only.

### Misc Permissions
<details>
  <summary>Expand</summary>
<table>
  <tr>
    <th>Permission</th>
    <th>Description</th>
    <th>Default</th>
  </tr>
  <tr>
    <td>playerdoll.doll</td>
    <td>Ability to use /doll subCommands</td>
    <td>Everyone</td>
  </tr>
  <tr>
    <td>playerdoll.dollmanage</td>
    <td>Ability to use /dollmanage subCommands (bypass most checkings)</td>
    <td>OP</td>
  </tr>
</table>
</details>

### Wildcards

Permissions below must assign manually by Permission Plugins
<details>
  <summary>Expand</summary>
<table>
  <tr>
    <th>Permission</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>playerdoll.command.*</td>
    <td>Wildcard for command</td>
  </tr>
  <tr>
    <td>playerdoll.globalflag.*</td>
    <td>Wildcard for global flag</td>
  </tr>
  <tr>
    <td>playerdoll.personalflag.*</td>
    <td>Wildcard for personal flag</td>
  </tr>
</table>
</details>

### GUI (Doll Setting) Permission

Permissions below must assign manually by Permission Plugins
<details>
  <summary>Expand</summary>
<table>
  <tr>
    <th>Permission</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>playerdoll.globalflag.glow</td>
    <td>Set Doll to Glow</td>
  </tr>
  <tr>
    <td>playerdoll.globalflag.gravity</td>
    <td>Set Doll to obey Gravity</td>
  </tr>
  <tr>
    <td>playerdoll.globalflag.hostility</td>
    <td>Whether Doll can be targeted by mobs</td>
  </tr>
  <tr>
    <td>playerdoll.globalflag.hide_from_list</td>
    <td>Set Doll to not being list by info command</td>
  </tr>
  <tr>
    <td>playerdoll.globalflag.invulnerable</td>
    <td>Set Doll to ignore damage</td>
  </tr>
  <tr>
    <td>playerdoll.globalflag.join_at_start</td>
    <td>Set Doll to Join automatically when Server Starts</td>
  </tr>
  <tr>
    <td>playerdoll.globalflag.large_step_size</td>
    <td>Set Doll to step up to 1 or 0.6 Block high</td>
  </tr>
  <tr>
    <td>playerdoll.globalflag.phantom</td>
    <td>Set Phantom Spawn when Long Awaken</td>
  </tr>
  <tr>
    <td>playerdoll.globalflag.pickable</td>
    <td>Set Doll to Pick up nearby items or Exp</td>
  </tr>
  <tr>
    <td>playerdoll.globalflag.pushable</td>
    <td>Whether Doll can be pushed by entities</td>
  </tr>
  <tr>
    <td>playerdoll.globalflag.real_player_tick_update</td>
    <td>Set Doll to tick update like real players</td>
  </tr>
  <tr>
    <td>playerdoll.globalflag.real_player_tick_action</td>
    <td>Set Doll to tick action like real players</td>
  </tr>
  <tr>
    <td> </td>
    <td> </td>
  </tr>
  <tr>
    <td>playerdoll.personalflag.admin</td>
    <td>Grant most access for Player</td>
  </tr>
  <tr>
    <td>playerdoll.personalflag.attack</td>
    <td>Grant command access for Player</td>
  </tr>
  <tr>
    <td>playerdoll.personalflag.despawn</td>
    <td>Grant command access for Player</td>
  </tr>
  <tr>
    <td>playerdoll.personalflag.dismount</td>
    <td>Grant command access for Player</td>
  </tr>
  <tr>
    <td>playerdoll.personalflag.drop</td>
    <td>Grant command access for Player</td>
  </tr>
  <tr>
    <td>playerdoll.personalflag.echest</td>
    <td>Grant command access for Player</td>
  </tr>
  <tr>
    <td>playerdoll.personalflag.exp</td>
    <td>Grant command access for Player</td>
  </tr>
  <tr>
    <td>playerdoll.personalflag.gset</td>
    <td>Grant command access for Player</td>
  </tr>
  <tr>
    <td>playerdoll.personalflag.hidden</td>
    <td>Become vanished</td>
  </tr>
  <tr>
    <td>playerdoll.personalflag.inv</td>
    <td>Grant command access for Player</td>
  </tr>
  <tr>
    <td>playerdoll.personalflag.jump</td>
    <td>Grant command access for Player</td>
  </tr>
  <tr>
    <td>playerdoll.personalflag.look</td>
    <td>Grant command access for Player</td>
  </tr>
  <tr>
    <td>playerdoll.personalflag.lookat</td>
    <td>Grant command access for Player</td>
  </tr>
  <tr>
    <td>playerdoll.personalflag.menu</td>
    <td>Grant command access for Player</td>
  </tr>
  <tr>
    <td>playerdoll.personalflag.mount</td>
    <td>Grant command access for Player</td>
  </tr>
  <tr>
    <td>playerdoll.personalflag.move</td>
    <td>Grant command access for Player</td>
  </tr>
  <tr>
    <td>playerdoll.personalflag.pset</td>
    <td>Grant command access for Player</td>
  </tr>
  <tr>
    <td>playerdoll.personalflag.set</td>
    <td>Grant command access for Player</td>
  </tr>
  <tr>
    <td>playerdoll.personalflag.slot</td>
    <td>Grant command access for Player</td>
  </tr>
  <tr>
    <td>playerdoll.personalflag.sneak</td>
    <td>Grant command access for Player</td>
  </tr>
  <tr>
    <td>playerdoll.personalflag.spawn</td>
    <td>Grant command access for Player</td>
  </tr>
  <tr>
    <td>playerdoll.personalflag.sprint</td>
    <td>Grant command access for Player</td>
  </tr>
  <tr>
    <td>playerdoll.personalflag.stop</td>
    <td>Grant command access for Player</td>
  </tr>
  <tr>
    <td>playerdoll.personalflag.strafe</td>
    <td>Grant command access for Player</td>
  </tr>
  <tr>
    <td>playerdoll.personalflag.swap</td>
    <td>Grant command access for Player</td>
  </tr>
  <tr>
    <td>playerdoll.personalflag.tp</td>
    <td>Grant command access for Player</td>
  </tr>
  <tr>
    <td>playerdoll.personalflag.turn</td>
    <td>Grant command access for Player</td>
  </tr>
  <tr>
    <td>playerdoll.personalflag.unsneak</td>
    <td>Grant command access for Player</td>
  </tr>
  <tr>
    <td>playerdoll.personalflag.unsprint</td>
    <td>Grant command access for Player</td>
  </tr>
  <tr>
    <td>playerdoll.personalflag.use</td>
    <td>Grant command access for Player</td>
  </tr>
</table>
</details>

***

## Command

Commands from PlayerDoll are registered by Brigadier, which is used by vanilla commands.<br>
_Should provide a better command inputting experience_.

### Hover Text

Helpful hover text display is provided in tab-suggestions when selecting `Doll target`
<details>
  <summary>Expand</summary>
<table>
  <tr>
    <th>Hover text</th>
    <th>Sub-commands</th>
  </tr>
  <tr>
    <td>Name of Doll owner</td>
    <td>spawn / give / remove</td>
  </tr>
  <tr>
    <td>Doll coordinates</td>
    <td>tp / despawn</td>
  </tr>
  <tr>
    <td>Doll facing</td>
    <td>look / turn</td>
  </tr>
  <tr>
    <td>Doll handheld slot</td>
    <td>slot</td>
  </tr>
  <tr>
    <td>Doll level</td>
    <td>exp</td>
  </tr>
  <tr>
    <td>Is riding</td>
    <td>mount / dismount</td>
  </tr>
  <tr>
    <td>Is sneaking</td>
    <td>sneak / unsneak</td>
  </tr>
  <tr>
    <td>Is sprinting</td>
    <td>sprint / unsprint</td>
  </tr>
  <tr>
    <td>Enabled flags</td>
    <td>set / gset</td>
  </tr>
  <tr>
    <td>players being pset</td>
    <td>pset</td>
  </tr>
  <tr>
    <td>Item on hands</td>
    <td>action commands</td>
  </tr>
</table>
</details>

***


##### Note: Certain commands are not usable in Spawn-Protection Area
<details>
  <summary>Expand</summary>
<table>
  <tr>
    <th>Command</th>
    <th>Permission</th>
    <th>Description</th>
    <th>Note</th>
  </tr>
  <tr>
    <td>attack</td>
    <td>playerdoll.command.attack</td>
    <td>Doll attacks(left click) towards it's line of sight</td>
    <td></td>
  </tr>
  <tr>
    <td>create name [skinName]</td>
    <td>playerdoll.command.create<br>playerdoll.argument.create.skin</td>
    <td>Register Doll to server</td>
    <td>skinName: Any authenticated player name<br>Offline server uses default skins</td>
  </tr>
  <tr>
    <td>despawn</td>
    <td>playerdoll.command.despawn</td>
    <td>Offline Doll and save Data</td>
    <td></td>
  </tr>
  <tr>
    <td>drop</td>
    <td>playerdoll.command.drop</td>
    <td>Drop item</td>
    <td></td>
  </tr>
  <tr>
    <td>dropStack</td>
    <td>playerdoll.command.drop</td>
    <td>Drop item in stack</td>
    <td></td>
  </tr>
  <tr>
    <td>dismount</td>
    <td>playerdoll.command.dismount</td>
    <td>Let Doll gets off from current vehicle/entity</td>
    <td></td>
  </tr>
  <tr>
    <td>echest</td>
    <td>playerdoll.command.echest</td>
    <td>Open Doll's ender chest</td>
    <td></td>
  </tr>
  <tr>
    <td>exp [all/level]</td>
    <td>playerdoll.command.exp</td>
    <td>Get Exp from Doll</td>
    <td>Default:1 level</td>
  </tr>
  <tr>
    <td>gset</td>
    <td>playerdoll.command.gset</td>
    <td>Set Doll settings for All players</td>
    <td>This will be overridden by pset</td>
  </tr>
  <tr>
    <td>info</td>
    <td>playerdoll.command.info</td>
    <td>Show Doll data</td>
    <td>Affected by hide_from_list flag</td>
  </tr>
  <tr>
    <td>inv</td>
    <td>playerdoll.command.inv</td>
    <td>Open Doll's inventory (snapshot)</td>
    <td>access actual inventory inside GUI</td>
  </tr>
  <tr>
    <td>jump</td>
    <td>playerdoll.command.jump</td>
    <td>Make Doll jumps</td>
    <td>Not support covert-player</td>
  </tr>
  <tr>
    <td>look</td>
    <td>playerdoll.command.look</td>
    <td>set Doll head to certain direction</td>
    <td></td>
  </tr>
  <tr>
    <td>lookat</td>
    <td>playerdoll.command.lookat</td>
    <td>Set Doll's head pointing to Entity</td>
    <td></td>
  </tr>
  <tr>
    <td>menu</td>
    <td>playerdoll.command.menu</td>
    <td>Open Doll's information panel</td>
    <td></td>
  </tr>
  <tr>
    <td>mount</td>
    <td>playerdoll.command.mount</td>
    <td>Assign Doll to ride on nearby vehicle/entity</td>
    <td></td>
  </tr>
  <tr>
    <td>move</td>
    <td>playerdoll.command.move</td>
    <td>Assign Doll to move in 4 directions</td>
    <td></td>
  </tr>
  <tr>
    <td>pset</td>
    <td>playerdoll.command.pset</td>
    <td>Set Doll settings for Specific player</td>
    <td>This will override gset</td>
  </tr>
  <tr>
    <td>remove</td>
    <td>playerdoll.command.remove</td>
    <td>Remove Doll and its Data immediately</td>
    <td>No recovery</td>
  </tr>
  <tr>
    <td>set</td>
    <td>playerdoll.command.set</td>
    <td>Open Doll settings</td>
    <td></td>
  </tr>
  <tr>
    <td>slot</td>
    <td>playerdoll.command.slot</td>
    <td>Set Doll's Handheld Slot</td>
    <td></td>
  </tr>
  <tr>
    <td>sneak</td>
    <td>playerdoll.command.sneak</td>
    <td>Set sneak</td>
    <td></td>
  </tr>
  <tr>
    <td>spawn</td>
    <td>playerdoll.command.spawn</td>
    <td>Spawn Doll at player</td>
    <td></td>
  </tr>
  <tr>
    <td>sprint</td>
    <td>playerdoll.command.sprint</td>
    <td>Set sprint</td>
    <td></td>
  </tr>
  <tr>
    <td>stop</td>
    <td>playerdoll.command.stop</td>
    <td>Stop All action</td>
    <td></td>
  </tr>
  <tr>
    <td>swapHands</td>
    <td>playerdoll.command.swap</td>
    <td>Swap item between main hand and off hand</td>
    <td></td>
  </tr>
  <tr>
    <td>tp</td>
    <td>playerdoll.command.tp</td>
    <td>Teleport Doll to player</td>
    <td></td>
  </tr>
  <tr>
    <td>turn</td>
    <td>playerdoll.command.turn</td>
    <td>Rotate Doll's head by yaw(horizontal) and pitch(vertical)</td>
    <td></td>
  </tr>
  <tr>
    <td>unsneak</td>
    <td>playerdoll.command.sneak</td>
    <td>Set unsneak</td>
    <td></td>
  </tr>
  <tr>
    <td>unsprint</td>
    <td>playerdoll.command.sprint</td>
    <td>Set unsprint</td>
    <td></td>
  </tr>
  <tr>
    <td>use</td>
    <td>playerdoll.command.use</td>
    <td>Doll uses/interacts(right click) towards it's line of sight</td>
    <td></td>
  </tr>
</table>
</details>
