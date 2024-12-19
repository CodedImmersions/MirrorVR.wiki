[<- Back](https://github.com/TheTechWiz5305/MirrorVR/wiki/Documentation)

# Player

## Setting the local player's color

This will change the local player's color to the preferred color.

_Arguments:_
1. `Color color` _The color to change the player's color to._

_Example:_
* `MirrorVRManager.SetColor(new Color(255, 255, 255));`

## Setting the local player's username

This will change the local player's username to the preferred name.

_Arguments:_
1. `string username` _The new player username_
2. `bool SaveWithPref` _Should the username be saved with Unity Player Prefs?_

_Example:_
* `MirrorVRManager.SetUsername("Testusername", true);`