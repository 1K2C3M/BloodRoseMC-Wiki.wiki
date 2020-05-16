# Plots
_Every player has access to the following commands that'll be listed below related to Plots. Not only that, but a description of what each command does will be provided._

## Basic Plot Commands
**/plot claim** - Claim the plot that you're currently on

**/plot auto** - Claim an available plot automatically

**/plot home** - Teleport to the home set at your plot

**/plot visit {username}** - Teleport to the home of other peoples plot

**/plot add {username}** - Allow a certain player to interact with your plot ( Player CAN'T use World Edit on the plot )

**/plot trust {username}** - Allow a certain player to interact with your plot ( Player CAN use World Edit on the plot )

**/plot deny {username}** - Deny a player from entering your plot at all

**/plot remove {username}** - Remove a player from the three categories such as added, trusted, or denied

**/plot delete** - Remove complete ownership of your plot and anything on it as well

**/plot clear** - Clears whatever is on your plot but you keep ownership of the plot

**/plot merge** - Merge the plot you're on with another plot you're looking at ( Must be both of your plots )

**/plot unlink** - Unlink plots that you have merged 

**/plot info** - Show information about your plot

**/plot near** - Show a list of all players on your plot

## Plot Flag Commands
**/plot flag list** - List all of the flags set on your plot

**/plot flag info {flag}** - Give information on what a certain flag does

**/plot flag remove {flag} {values}** - Remove a certain flag on your plot

### Plot Flags Available For Use ( Use /plot flag set before each flag )
**Greeting {message}** - Add a message that is sent to players upon entering your plot

**Farewell {message}** - Add a message that is sent to players upon leaving your plot

**Fly {true|false}** - Either enable or disable flying on your plot despite the gamemode a player is in

**Time {tick number}** - Set the time on your plot that'll push through to other players on your plot as well

## Set Plot Commands
**/plot set home** - Set the location of which /plot home is at your current location on your plot

**/plot set biome {biome name}** - Set the biome of your plot

**/plot set gamemode {gamemode}** - Set the default gamemode that'll force players into upon entering your plot

## Other Plot Commands
**/plot alias {set|remove} {name}** - Either remove or set the plot name

**/plot confirm** - Confirm a pending plots action

**/plot list {mine,shared}** - Show a list of plots related to them being your plots or those plots who have you trusted or added

***

# World Edit
_Every player has access to the following commands that'll be listed below related to World Edit. Not only that, but a description of what each command does will be provided. Voting isn't required to use World Edit on the server!_

## Basic World Edit Commands
**//help** - View all World Edit commands

**//wand** - Obtain a wooden axe used to set position 1 ( left click ) and position 2 ( right click )

**//pos1** - Set position 1 to your current location

**//pos2** - Set position 2 to your current location

**//undo** - Undo your previous World Edit action

**//redo** - Redo a World Edit action that you undid

**//copy** - Copy a selection you've made to your clipboard

**//cut** - Cut a selection you've made to your clipboard

**//paste** - Paste the clipboards content

## Special Selection Commands

**//hpos1** - Set position 1 to a block you're looking at

**//hpos2** - Set position 2 to a block you're looking at

**//contract {amount} {reverse amount} {direction}** - Edit a selection made without having to remove or add blocks based on the player's facing or map direction

**//shift {amount} {direction}** - Shift a selection made a certain amount of blocks in a certain direction

**//outset {amount}** - Increase a region made in all directions by a certain amount of blocks

**//inset {amount}** - Decrease a redion made in all directions by a certain amount of blocks

**//size** - Get information about your selection

**//count {block name}** - Get the amount of a certain block in a region made

**//distr** - Get the distribution of blocks in a selection you've made

**//sel | //desel** - Select or deselect a region

**//expand {vert|amount} {reverse amount} {direction}** - Expand a region depending on the arguments. _Amount_ is the amount of blocks to expand the selection by. _Vert_ is when you expand the region in a vertical column. _Reverse amount_ is expanding the region a certain amount of blocks in the other direction with _direction_ being the direction you'd like to expand your region

## Region Commands

***

# Events
_TryphaPlex provides players with a unique system known as Events! Players are allowed to set event warps at their plot for other players to teleport to. So no more having to say in chat to TP to you for a specific thing!_

## Event Commands

**/event help** - Get a list of event commands in game

**/event** - Open the in game GUI for events

**/event {event name}** - Teleport to an event made by a player

**/event set {event name}** - Create an event at the location you're standing

**/event remove {event name}** - Remove an event that is yours

**/event desc set/remove {event name} {description}** - Set a description to give players more information on what your event is about

**/event list** - List all the currently running events on the server

**/event icon {set|remove} {event name}** - Either set your event icon to the item in your hand or remove the icon currently set for your event

**/event category {event name} {category name}** - Set your event to a specific category ( All categories are found in /event )

**/event lock {event name}** - Disable people from being able to teleport to your event

**/event reset {event name}** - Change the location at which players are teleported to when going to your event

**/event rename {event name} {new event name}** - Change the name of your event

***

# Building-Related
_Every player has access to the following commands that'll be listed below related to aiding in building on Creative Plots._

## Night Vision
**/nv** - Toggle on and off infinite Night Vision

## NoClip
**/nc** - Toggle on and off NoClip. NoClip is when you go into spectator mode automatically when coming into contact with a block and then upon not being in contact with a block you'll be put automatically back into creative mode.