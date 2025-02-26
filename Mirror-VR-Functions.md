[<- Back](https://github.com/TheTechWiz5305/MirrorVR/wiki/Documentation)

# Mirror VR Functions

This documentation will explain to you how to do simple things like RPC's.

## RPC

### Server/host to client

> [!WARNING]
Can only be executed by **server/host**. Will print a warning if tried to execute as client.

Simply add the `[ClientRpc]` attribute to a void and when called, it's code will be executed on all the clients.

### Client to server/host

> [!WARNING]
Can only be executed by **clients**. Will print a warning if tried to execute as server/host.

Simply add the `[Command]` attribute to a void and when called, it's code will be executed on the server/host.

## SyncVar

Working on it...