# LAMBS Danger FSM - variables and functions
The mod adds a few unique variables to individual units and groups to read information and to enable control. 

### Group variables
Group leaders are equipped with an extra layer of AI. The group or tactical assessment component covers such things as calling for artillery, coordinated building assaults, hiding from tanks or airplanes, remanning static weapons, scanning with binoculars, and additional levels of extra-group communication.

`<group> setVariable ["lambs_danger_disableGroupAI",true];`

### Unit variables 
The enhanced behaviours of the mod are easily toggled. The unit FSM may be dynamically deactivated during play. The individual AI handles such things as entering buildings, the reaction state to combat, panicking and various other core LAMBS Danger FSM features. 

`<unit> setVariable ["lambs_danger_disableAI",true];`


### Formation variable
With the group AI active it is possible to configure formation changes on first contact. The formation change is run on the 'Contact' event. Possible uses could be to change the unit from a patrolling formation to a CQC mode, or some other preferred variation.

`<group> setVariable ["lambs_danger_dangerFormation","FILE"];`

## Functions
Documentation for most of the functions can be read from the GitHub itself. The header for each mod includes a description and example of use. Among the _public _ and more utilitarian functions are those pertaining to the unique waypoints added by the mod.  These are described below: 

### Waypoint Functions

**WARNING!** 
TaskX Functions, Waypoints, and Modules must be Executed where the AI is local, and the AI must stay on that client.

**taskRush**
The AI will move with perfect knowledge towards any player unit within range.  While not fearless, the AI is very aggressive and will enter buildings. The AI will know the player location but not targeting information-- the AI must still locate the enemy to start shooting.  Perfect for Black Hawk Down style scenarios or mad dashes through Tanoan jungles. Or both! 

`[bob, 500] spawn lambs_wp_fnc_taskRush;`

**taskHunt**
An LRRP patrol style script that has the unit slowly patrol in an area which gradually centers on the nearest player, within the defined range. Good for having patrols that must absolutely trigger or when you need to be careful with your AI resources and want only a single patrol which will generate some heat. 

`[bob, 500] spawn lambs_wp_fnc_taskHunt;`


**taskCreep**
Have the AI stalk, raptor style, the player forces. The group will attempt to move as close as possible before unleashing a hailstorm of fire. Sneaky, stealthy and quite scary. 

`[bob, 500] spawn lambs_wp_fnc_taskCreep;`

**taskGarrison**
The AI will take up building positions and man static weapons within a set range. Units will remain static until a triggered, the trigger may be taking damage, shooting weapons, or being near an enemy fire. 

`[bob, bob, 50] call lambs_wp_fnc_taskGarrison;`

## Eventhandlers
LAMBS danger.fsm adds many new event handlers to a CBA framework. Look to the sidebar for a full-on description. 