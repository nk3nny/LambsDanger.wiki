# LAMBS Danger FSM - variables and functions
The mod adds a few unique variables to individual units and groups to read information and to enable control. 

### Group variables
Group leaders are equipped with an extra layer of AI. The group, or tactical assessment component covers such things as calling for artillery, coordinated building assaults, hiding from tanks or airplanes, remanning static weapons, scanning with binoculars, and additional levels of extra-group communication.

`this setVariable ["lambs_danger_dangerAI","disabled"];`

Notice that the setting is a string, 'disabled'. The reason for this is because current thinking is to create AI packages. A package is a set of scripted behaviors which will make it possible emulate certain types of troops:  recon troops that prefer hiding,  dumb charging miltia, or even canny insurgents that try to hide their weapons. This approach is currently being explored and may see changes in future versions.  For now the variable will remain stable. 

### Unit variables 
The enhanced behaviours of the mod are easily toggled. The unit FSM may dynamically deactivated during play. The individual AI handles such things as entering buildings, the reaction state to combat, panicking and various other core LAMBS Danger FSM features. 

`this setVariable ["lambs_danger_disableAI",true];`


## Functions
Documentation for most of the functions can be read from the gitHub itself. The header for each mod includes a description and example of use. Among the _public _ and more utilitarian functions are those pertaining to the unique waypoints added by the mod.  These are described below: 

### Waypoint Functions

**taskRush**
The AI will move with perfect knowledge towards any player unit within range.  While not fearless, the AI is very aggressive and will enter buildings. The AI will know player location but not targeting information-- the AI must still locate the enemy to start shooting.  Perfect for Black Hawk Down style scenarios or mad dashes through Tanoan jungles. Or both! 

`[bob, 500] spawn lambs_wp_fnc_taskRush;`

**taskHunt**
A LRRP patrol style script that has the  unit slowly patrol in an area which gradually centers on the nearest player, within the defined range. Good for having patrols which must absolutely trigger or when you need to be careful with your AI resources and want only a single patrol which will generate some heat. 

`[bob, 500] spawn lambs_wp_fnc_taskHunt;`


**taskCreep**
Have the AI stalk, raptor style, the player forces. The group will attempt to move as close as possible before unleashing a hailstorm of fire. Sneaky, stealthy and quite scary. 

`[bob, 500] spawn lambs_wp_fnc_taskCreep;`

**taskGarrison**
The AI will take up building positions and man static weapons within a set range. Units will remain static until a triggered, the trigger may be taking damage, shooting weapons, or being near enemy fire. 

`[bob, bob, 50] call lambs_wp_fnc_taskGarrison;`

## Eventhandlers
LAMBS danger.fsm adds many new event handlers to a CBA framework. Look to the sidebar for a full on description. 