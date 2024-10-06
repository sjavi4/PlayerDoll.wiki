## Basic Config

```MiniYAML

# Custom Server Mod
# If plugin has detected the Mod wrongly,
# or you are using Unknown Server Mod, you can manually set the Mod.
# Leave it blank when you are already using popular Branches, otherwise write a most suitable one
# 'Spigot' / 'PaperSeries' (include Paper/Purpur/...) / 'Folia'

server-mod: ''

# Language file
# it loads language/EXAMPLE.yml
plugin-language: default

# Should plugin check for new updates
check-update: true

# Force Replacing old configs to the latest configs (base on config version)
# true: Replace all existing configs with default value (with comments)
# false: adding new keys to the current one (without comments)
update-replace-config: false

# What identifier should Doll spawn with
# Must be 0 or 1 letter
# Should avoid common character (username available / being used by other plugins)
# Some characters will cause confusion to Vanilla Command System and other Plugins
doll-identifier: '-'

# Any Doll name that shouldn't be used
# Lowercase
preserved-doll-name:
    - ''

# Should Server adjust player count to ensure the capacity of real player does not change
adjustable-max-player: true

# How many doll can spawn in the server
# -1 : unlimited, 0 : none
server-max-doll-spawn: -1

# Should Server broadcast these events
broadcast-doll-death: true
broadcast-doll-join: false
broadcast-doll-disconnect: false

# Will doll info being displayed on Ping status
# This affects the display of online counts and max player counts
display-doll-when-ping: false

# Will doll with hidden flag can be seen by OP
# Include Tab list and player model in world
# If hidden, no physical interaction can be done to Doll by Player
op-can-see-hidden-doll: true

# Add permission to all Dolls
# It could be helpful in some circumstances
doll-permission:
  - ''

# Delay between each message (in tick)
# Avoid Spamming message too fast
chat-when-join-interval: 10

# What to say by Doll when Joined
# Each element represents a message
# Use "/" to indicate command
# Execution order : from top to bottom
# Variables : %name% -> Player Name; %uuid% -> Player UUID
chat-when-join:
  - ''

# Manipulate player when Joining Server
# To support some doll actions
# Converted Player will be kicked automatically if server Reload / Shutdown
convert-player: false

# Broadcast kick reason for converted player
# Call when server is reload or shutdown
broadcast-convert-shutdown: true

# Should Doll connections use specified Proxy-IP and Proxy-Port
# Instead of default 127.0.0.1:25565
# If BungeeCord has enabled, this option will be ignored
force-proxy-ip: false

# Proxy IP (BungeeCord / Other)
# Doll will connect to this when proxy-type is not empty
# see proxy server config
proxy-ip: 127.0.0.1

# Proxy Port (BungeeCord)
# for joining server
# see proxy server config
proxy-port: 25565

# Auto Join Delay
# The delay between each Joining of Doll
# Adjust by real performance
# in second
auto-join-delay: 1

```

***

## Flag Config

```MiniYAML

Global-Flag:
  echest: ENDER_EYE
  glow: GLOW_INK_SAC
  gravity: GRAVEL
  hide_from_list: TINTED_GLASS
  hostility: TARGET
  inv: CHEST_MINECART
  invulnerable: TOTEM_OF_UNDYING
  join_at_start: RECOVERY_COMPASS
  large_step_size: STONE_STAIRS
  phantom: PHANTOM_MEMBRANE
  pickable: HOPPER
  pushable: ARMOR_STAND
  real_player_tick_update: CARROT_ON_A_STICK
  real_player_tick_action: FISHING_ROD

Personal-Flag:
  admin: WOODEN_PICKAXE
  attack: WOODEN_SWORD
  despawn: CRYING_OBSIDIAN
  dismount: ACTIVATOR_RAIL
  drop: DROPPER
  echest: ENDER_EYE
  exp: EXPERIENCE_BOTTLE
  gset: CRAFTING_TABLE
  hidden: SPECTRAL_ARROW
  inv: CHEST_MINECART
  jump: RABBIT_FOOT
  look: SPYGLASS
  lookat: OBSERVER
  menu: BARREL
  mount: MINECART
  move: POWERED_RAIL
  pset: FURNACE
  set: LECTERN
  slot: HOPPER
  sneak: MAGMA_BLOCK
  spawn: RED_BED
  sprint: ICE
  stop: BLAZE_POWDER
  strafe: OAK_BOAT
  swap: DAYLIGHT_DETECTOR
  tp: ENDER_PEARL
  turn: IRON_TRAPDOOR
  unsneak: MAGMA_BLOCK
  unsprint: ICE
  use: OAK_BUTTON
```

***

## Perm Config

```MiniYAML
# Add permissions from this file to your permission group
# These settings are suggested to set under groups

# Examples are not required to follow exactly

# Example
# max-doll-create:
#   a: 1
#   b: 2
# for group A, use [playerdoll.perm.max-doll-create.a]
# to set players in group A can create 1 doll.
# for group B, use [playerdoll.perm.max-doll-create.b]
# to set players in group B can create 2 dolls.

# Example
# max-doll-create:
#   default: 1
#   disallow: 0
#   allow: 1
#   other: 100
# players who have permission [playerdoll.perm.max-doll-create.allow]
# will be able to create up to 1 doll.

# If not enabled, players are not limited from these settings
# If enabled, please provide default value to default group
enable: false

# Key - value pairs

# should follow ascending order of permission level (default -> higher level -> op)
playerdoll:
  perm:
    max-doll-create: # playerdoll.perm.max-doll-create
      default: 1
      # Add other integer value here
    doll-prefix: # playerdoll.perm.doll-prefix
      default: '[BOT]'
      # Add other quoted string value here
    doll-suffix:
      default: ''
      # Add other quoted string value here
```