## Description:

This function is normally called from [A3PEinit.sqf](https://github.com/Battlekeeper/Arma3PerformanceExtension/wiki/A3PEInit.sqf). This function does the calculations to determine if a player can see a certain object. It then calls [fn_hideClient.sqf](https://github.com/Battlekeeper/Arma3PerformanceExtension/wiki/fn_hideClient.sqf) to hide or show objects.

## Syntax:

[player, unitsArray, deadUnitsArray, playersArray, vehiclesArray] call A3PE_fnc_hideServer;

## Parameters:

1. **player - object**
* player who you want to calculate what they can see
2. **unitsArray - array**
* Array of alive units that you want to calculate if the player can see
3. **deadUnitsArray - array**
* Array of dead units that you want to calculate if the player can see
4. **playersArray - array**
* Array of players that you want to calculate if the player can see
5. **vehiclesArray - array**
* Array of vehicles that you want to calculate if the player can see


## Return Value:

none

## Examples:

```sqf
[player,allUnits,allDeadMen,allPlayers,vehicles] call A3PE_fnc_hideServer;
```

