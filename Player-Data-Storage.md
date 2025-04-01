# Player Data Storage

## Retrieving Data

Will return a raw string of the file's content.

_Arguments:_
1. `string FileName` _The name of the file you want to retrieve. Includes file extension._
2. `Action<string> Callback` _The callback that will contain your raw string content._

_Example:_
> `MirrorVRDataStorage.PlayerDataStorageRetrieveContent("example.txt", result => { Debug.Log(result); } );`

## Storing Data