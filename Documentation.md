# Mirror VR Documentation

Hello this is the documentation for Mirror VR.
This is about explaining features, not installing Mirror Vr. You can find the installation guide [here](https://github.com/TheTechWiz5305/MirrorVR/wiki/Installation)

## Contents
* [Lobby](https://github.com/TheTechWiz5305/MirrorVR/wiki/Documentation#lobby)
* [Host Migration](https://github.com/TheTechWiz5305/MirrorVR/wiki/Documentation#host-migration)
* [Player](https://github.com/TheTechWiz5305/MirrorVR/wiki/Documentation#player)
* [Basic Networking Functions](https://github.com/TheTechWiz5305/MirrorVR/wiki/Documentation#basic-networking-functions)

### Lobby

***

**Creating a room**

**WARNING WE STRONGLY RECOMMEND TO NOT USE THIS METHOD, USE `MirrorVRManager.JoinOrCreateLobby` INSTEAD**

Can cause room duplicates.

Creates a new lobby with a specified code and joins to client to it.

In order to call this method the client needs to be logged in. 

Calling this method while in an active lobby will disconnect the client from the lobby.

_Arguments:_
1. `string roomcode` _The lobby code of the lobby that will be created._

_Examples:_

* `MirrorVRManager.CreateLobby("Example Lobby");`

***

**Joining a lobby**

Makes the client join a specific lobby using a code.

The lobby to join must exist.

In order to call this method the client needs to be logged in. 

Calling this method while in an active lobby will disconnect the client from the lobby.

_Arguments:_
1. `string roomcode` _The lobby code of the target lobby to join._

_Examples:_
* `MirrorVRManager.JoinLobby("Example Lobby");`

***

**Join or create lobby**

This the most efficient way of creating a lobby and we strongly recommend to use this instead of `MirrorVRManager.CreateLobby`.

This will try to create a room but if the lobby with the code already exists the client will join that room.

In order to call this method the client needs to be logged in. 

Calling this method while in an active lobby will disconnect the client from the lobby.

***

### Host Migration

***

### Player

***

**Setting the local player's color**

This will change the local player's color to the preferred color.

_Arguments:_
1. `Color color` _The color to change the player's color to._

_Example:_
* `MirrorVRManager.SetColor(new Color(255, 255, 255));`

***

### Basic Networking Functions

***
