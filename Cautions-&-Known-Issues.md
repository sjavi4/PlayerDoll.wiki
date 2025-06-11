## Caution for Folia Servers

- Please **Avoid** Doll entering regions containing **Handheld** / **Hanging Maps** of specific Region. Server will very likely to crash due the map is tracking the Doll.

**Temoprary Solution**: Edit`paper-world-defaults.yml` and change the value of `item-frame-cursor-update-interval` to 0


***
### Proxy Connections

<details>
  <summary><b>BungeeCord connection (unsupported since v2.0)</b></summary>
If you are running server 1.20.4-, shortcut interactions, GUI commands are not usable.
<br>
Instead, perform command directly in chat.
<br>
<br>
When <b>BungeeCord Mode</b> is enabled:
<br>
-  Doll <i>auto join</i> requires at least 1 player in server, and Doll will start joining afterwards in 5 seconds when the first real Player has joined.
<br>
<br>
When <b>BungeeCord Mode</b> is disabled:
<br>
-  Doll will connect to the local address automatically. 
</details>

<details>
  <summary><b>Velocity connection</b></summary>
Doll can join directly without any setup.
</details>

<details>
  <summary><b>Proxy-Protocol connection</b></summary>
Not Tested.
</details>

***

## Known Issue
The issues stated here are not likely to be fixed due to complicated behaviour

- Doll cannot be push by piston with Slime block correctly
- Doll causes Crash in Folia servers when Map is tracking Regions containing Doll