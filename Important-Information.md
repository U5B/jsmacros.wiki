# Info
Each script should be run as a service. The service menu can be accessed by opening the JsMacros GUI (default keybind: 'K') and clicking 'Services' in the bottom-left corner.

# Configuration
Config files are located at `<minecraft directory>/config/jsMacros/Macros/config`.

# Scripts
## GlowHealth
Make players shiny with their health color. Uses Minecraft's built-in glowing effect to display the health of players around you.  
For those who cannot play with the glowing effect, a module to display the health of nearby players can be used. It has similar functionality to the Wynn PartyFrames mod but without the fancy health bars.  
[GlowHealth Demostration](https://www.youtube.com/watch?v=Y2q-RMoxbn4)

| Command | Usage | Example |
| --- | --- | --- |
| `/glowhealth help` | Prints usage menu |
| `/glowhealth draw toggle <true/false>` | Toggle for the DrawHealth overlay, an alternative to glowing | `/glowhealth draw toggle true` to turn it on |
| `/glowhealth draw move <x> <y> <align>` | Move overlay. `x` and `y` is position in pixels. Align is text alignment. | `/glowhealth draw move 900 150 right` moves overlay to 900 right, 150 down with right-align text |
| `/glowhealth preset <preset>` | Set a preset for glowing, persist and raytrace only work on 1.18.2 Fabric for now | `/glowhealth preset default` |
| `/glowhealth toggle <true/false>` | Toggle entire module on and off via command | `/glowhealth toggle true` |
| `/glowhealth whitelist \<add/remove\> \<player\>` | Add and remove a player to the whitelist. Case Sensitive | `/glowhealth whitelist add Beatq` |
| `/glowhealth whitelist list` |  list all whitelist players |
| `/glowhealth whitelist clear` | clear the whitelist |
| `/glowhealth whitelist toggle <true/false>` | toggle the whitelist on and off | `/glowhealth whitelist toggle true` |

| Presets | Description | Through Walls |
| --- | --- | --- |
| espGlowing | only players' health with glowing can be seen through walls | yes (for glow) |
| espLegit | players' health can be seen through walls | no |
| persistGlowing | one glowing player's health that is trackable through walls | yes (for glow) |
| persistLegit | one player's health | no |
| raytraceGlowing | aim at a glowing player to view their health | yes (for glow) |
| raytraceLegit | aim is required to view their health | no |
| custom | use options in `./config.json` |
| reset | reset options to default |

## StonkCalc
* Do you mistrade due to calculation errors?  
* Do you mix up the prices listed on the barrels?

Introducing StonkCalc!  An easy-to-use market calculator.  
Simply right click a supported sign to store prices. (*Supports StonkCo signs out of the box*)  
* Buy 5 items: `/stonk buy 5`  
* Sell 5 items: `/stonk sell 5` 
 
For unsupported signs, you can manually input data with `/stonk calc`  
More information down below.  
For an alternative website calculator for Monumenta, see [Deine's Calculator](https://keen-lumiere-df75bd.netlify.app/html/money_calculator.html)  
[StonkCalc Showcase](https://www.youtube.com/watch?v=pQzBVYwz4UA)  

| Command | Usage | Example |
| --- | --- | --- |
| `/stonk help` | Prints usage menu |
| `/stonk calc <currency> <price> <amount>` | currency is a Monumenta currency, price is price of item, amount is item amount | Example: `1 item for 69ccs` and if you buy 5 items would be `/stonk calc ccs 69 5`. |
| Following commands requires a "StonkCalc" formatted sign |
| `/stonk buy <item amount>` | Uses stored buy price with item amount | `/stonk buy 5` |
| `/stonk sell <item amount>` | Uses stored sell price with item amount | `/stonk sell 5` |

### The StonkCalc Sign Format
| Line # | Example | Usage | Description 
| --- | --- | --- | --- |
| Line 1 | `Soul` | Item Name | This is used to display what item the customer is trading |
| Line 2 | `_______________` | Spacer | 15 `_` are used as a seperator. |
| Line 3 | `Buy for 1.25 hxp` | Buy Price | Number follows `##.##`. Example are below. |
| Line 4 | `Sell for 64 ccs` | Sell Price | Format for number and currency below |

| Format | Description | Example |
| --- | --- | --- |
| `##.##` | Any number with a character length of 5. | `1.75`, `1` or `10.25` |
| `<currency>` | A lowercase string with the currency used | [`cs`,`ccs`,`hcs`,`xp`,`cxp`,`hxp`] |

## POI
Command: `/poi <poi name>`  
Example: `/poi Whitecliffe Citadel`, `/poi citadel`  
Useful for finding out bounty locations without searching through the advancements page.  
* POI names are tab-completable 
* However, a tag can be used instead (ex: `citadel`)
  and it would return multiple results (ex: `Whitecliffe Citadel`, `Weathered Citadel`)

## Compass
Command: `/compass <x> <y> <z>`
Left click a compass to show coordinates to where the compass is pointing to.  
* Coordinates may not update unless you left-click twice

## MEffects
Display Monumenta custom effects on your HUD.  

| Command | Usage | Example |
| --- | --- | --- |
| `/meffects help` | prints usage menu |
| `/meffects move <x> <y> <align>` | x is horizontal position, y is vertical position, align is text alignment | `/meffects move 500 150 right` |

# TODO
* ~~Add whitelist command to GlowHealth (can set custom whitelist in config.json).~~  
* ~~Add /compass command to Compass to input coordinates.~~  
* Create a script for quests, enchantments and town descriptions.  
* ~~Create a script for Monumenta ~~StonkCo~~ Market calculations.~~
* Add keybinds/command toggles to scripts.