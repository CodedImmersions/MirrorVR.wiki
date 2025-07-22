[<- Back](https://github.com/TheTechWiz5305/MirrorVR/wiki/Documentation)

# Host Migration

## Mirror VR Host Migration Controller

> [!WARNING]
> This component can be unstable.

> [!CAUTION] 
> This component requires to be a **child object of the gameobject** that contains the **MirrorVRManager** component.

## Functionality

This script will handle host migration for you!
All you will need to do is attach it to a GameObject under the MirrorVRManager.
We are still working on making it better; It may not be smooth.

## Info

_Required components:_
1. **NetworkIdentity**
2. **HMSkip**

# How it works:
The system starts when the second player joins the lobby. The current server can now send a Network Message whenever someone joins or leaves the lobby, informing everyone who the next host will be, so they are ready for when it happens. At the same time, scene backup begins. It backs up all SyncVar data, object positions, and prefabs, saving them in JSON format. Also, all players in the lobby subscribe to a callback from EOS whenever the lobby owner is changed (aka when the next player is promoted). When the host leaves, the lobby is set up to automatically transfer lobby ownership to the next person in line, using the [DisableHostMigration](https://dev.epicgames.com/docs/game-services/lobbies-and-sessions/lobbies/lobbies-intro#:~:text=bDisableHostMigration) option. When the ownership is transferred (the new host is promoted), the users will know instantly, most of the time. If it's not instantly, it's within 20 seconds of the host leaving. Instead of leaving the lobby in EOS, the players stay in it to save connection time, and instead disconnect on the Mirror end with `NetworkManager.singleton.StopClient();`. If the player is told to be the next host from the Network Message, they will start the server on the Mirror end, which hosts a new server on the same lobby ID, then they restore all the saved backup data. If the player is not the next host, they will simply call `NetworkManager.singleton.StartClient();` with a URI attached to connect back. Now everyone is back again! If nothing goes wrong, the whole connection process can be less than a second!