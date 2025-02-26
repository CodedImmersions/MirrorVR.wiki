[<- Back](https://github.com/TheTechWiz5305/MirrorVR/wiki/Documentation)

# Lobby

## Creating a room

> [!WARNING]
We recommend to **NOT** use this because it can cause lobby duplicates, use `MirrorVRManager.JoinOrCreateLobby` instead.

Can cause room duplicates.

Creates a new lobby with a specified code and joins to client to it.

In order to call this method the client needs to be logged in. 

Calling this method while in an active lobby will disconnect the client from the lobby.

_Arguments:_
1. `string roomcode` _The lobby code of the lobby that will be created._

_Examples:_

* `MirrorVRManager.CreateLobby("Example Lobby");`

## Joining a lobby

Makes the client join a specific lobby using a code.

The lobby to join must exist.

In order to call this method the client needs to be logged in. 

Calling this method while in an active lobby will disconnect the client from the lobby.

_Arguments:_
1. `string roomcode` _The lobby code of the target lobby to join._

_Examples:_
* `MirrorVRManager.JoinLobby("Example Lobby");`

## Join or create lobby

This the most efficient way of creating a lobby and we strongly recommend to use this instead of `MirrorVRManager.CreateLobby`.

This will try to create a room but if the lobby with the code already exists the client will join that room.

In order to call this method the client needs to be logged in. 

Calling this method while in an active lobby will disconnect the client from the lobby.