# LAMBS Danger FSM - event handlers
Event handlers is a framework where code is triggered when some event occurs. The vanilla game comes with a [large number](https://community.bistudio.com/wiki/Arma_3:_Event_Handlers) and LAMBS Danger FSM extends this further. 

### CBA Event handlers
The new event handlers are added via the [CBA mod interface](https://github.com/CBATeam/CBA_A3/wiki/Extended-Eventhandlers). Follow the link for further documentation.  Below is a list of unique LAMBS Danger FSM handlers: 

### LAMBS specific event handlers
* OnCheckBody
* OnArtilleryCalled
* OnAssess
* OnContact
* OnPanic
* OnInformationShared

### Example of use
```sqf
["lambs_danger_OnPanic", {
    params ["_unit", "_group"];
    hint format ["%1 from group %2 has Panic!", name _unit, _group];
}] call CBA_fnc_addEventHandler;
```

### Pre-2.0 variables
If you came to the mod before CBA implementation, you may be familiar with the group variable "lambs_code". This is now defunct and deprecated having been replaced by the event handlers demonstrated above. 
***

***
