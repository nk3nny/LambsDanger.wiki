# LAMBS Danger FSM - event handlers
Event handlers are a framework where code is triggered when some event occurs. The vanilla game comes with a [large number](https://community.bistudio.com/wiki/Arma_3:_Event_Handlers) and LAMBS Danger FSM extends this further. The Lambs Danger Events are only Getting Called where the Unit is Local.

### CBA Event handlers
The new event handlers are added via the [CBA mod interface](https://github.com/CBATeam/CBA_A3/wiki/Extended-Eventhandlers). Follow the link for further documentation.  Below is a list of unique LAMBS Danger FSM handlers: 

### LAMBS specific event handlers
Name | Event Name | Arguments | Description  
---|---|---|---
OnCheckBody | lambs_danger_OnCheckBody | _unit `<Object>`, _groupOfUnit `<Group>`, _body `<Object>` | Called when a Units Checks a Body
OnArtilleryCalled | lambs_danger_OnArtilleryCalled | _unitThatCalledArtillery `<Object>`, _groupOfUnit `<Group>`, _ArtilleryGun `<Object>`, _TargetPosition `<Array<Number>>` | Called when a Squad Leader Calls Artillery Support
OnAssess | lambs_danger_OnAssess | _unit `<Object>`, _groupOfUnit `<Group>`, _enemys `<Array<Object>>` | Called when a Leader assess the current Situation
OnContact | lambs_danger_OnContact | _unit `<Object>`, _groupOfUnit `<Group>`, _target `<Object>`| Called when a Leader gets into Contact 
OnPanic | lambs_danger_OnPanic | _unit `<Object>`, _groupOfUnit `<Group>` | Called when a Unit falls into the Panic State
OnInformationShared | lambs_danger_OnInformationShared | _unit `<Object>`, _groupOfUnit `<Group>`, _target `<Object>`, _groups `<Array<Groups>>` | Called when a Unit Shares Informations

### Example of use
```sqf
["lambs_danger_OnPanic", {
    params ["_unit", "_group"];
    _unit playAction "Surrender";
}] call CBA_fnc_addEventHandler;
```

### Pre-2.0 variables
If you came to the mod before CBA implementation, you may be familiar with the group variable "lambs_code". This is now defunct and deprecated having been replaced by the event handlers demonstrated above. 
***

***