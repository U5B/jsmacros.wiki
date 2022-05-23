# Info
Each script should be run as a service. The service menu can be accessed by opening the JsMacros GUI (default keybind: 'K') and clicking 'Services' in the bottom-left corner.

# Configuration
## GlowHealth
Command: `/glowhealth <preset>`  
Allows use of presets for different amounts of glow.
config.json will be generated on first run.
| Presets | Description | Through Walls |
| --- | --- | --- |
| espBlatant | players' health can be seen through walls | yes
| espGlowing | only players' health with glowing can be seen through walls | yes (for glow)
| espLegit | players' health can be seen through walls | no
| persistBlatant | one player's health, but trackable through walls | yes
| persistGlowing | one glowing player's health that is trackable through walls | yes (for glow)
| persistLegit | one player's health | no
| raytraceBlatant | aim at a player to view their health | yes
| raytraceGlowing | aim at a glowing player to view their health | yes (for glow)
| raytraceLegit | aim is required to view their health | no
| custom | use options in `./config.json` | maybe
| reset | reset options to default | maybe
## POI
Command: `/poi <poi name>  
Useful for finding out bounty locations without searching through the advancements page.  
POI names are tab-completable 
However, a tag can be used instead (ex: 'citadel')
and it would return multiple results (ex: 'Whitecliffe Citadel', 'Weathered Citadel')
## leftClickCompass
Left click a compass to show coordinates to where the compass is pointing to.  
Coordinates may not update unless you left-click a few times. 

# TODO
Add whitelist command to GlowHealth (can set custom whitelist in config.json).
Add /compass command to leftClickCompass to input coordinates.
Create a script for quests, enchantments and town descriptions. 