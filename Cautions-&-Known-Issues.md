## Caution

For server owner who is running in Folia types.
- Please **Avoid** Doll entering regions containing **Handheld** / **Hanging Maps** of specific Region. Server will very likely to crash due the map is tracking the Doll.

**Temoprary Solution**: Goto `paper-world-defaults.yml` and change the value of `item-frame-cursor-update-interval` to 0


***

### BungeeCord connection

If you are running server 1.20.4- with BungeeCord, shortcut / GUI commands are not usable. (You can perform command directly in chat)

Doll will connect to the local address automatically when BungeeCord mode is off.

When BungeeCord mode is on, Doll auto join feature requires at least 1 player in server.

When the first player joined, doll will start joining 1 by 1 after 5 seconds.

***

For Velocity connections. Doll can join directly without any setup

For Proxy-Protocol connections, is not supported, and not being able to support in short time (no proxy protocol setup)

Welcome to report any issues (performance, bugs, suggestions, feedback, compatibility tests)


***

## Known Issue
The issues stated here are not likely to be fixed due to complicated behaviour

If you wish to help PlayerDoll to become better, it is welcome to contribute this project.

- Doll cannot update certain vehicles while mounting
- Doll cannot be push by piston with Slime block correctly
- Doll causes Crash in Folia servers when Map is tracking Regions containing Doll (Temporary solution is provided above)