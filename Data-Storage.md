# Player Data Storage

## Reading Data

Reading data is really simple, you just need the name of the file.

_Arguments:_
1. `string FileName` _The name of the file you want to retrieve. Includes file extension._
2. `Action<string> Callback` _The callback that will contain your content._

_Example:_
* `PlayerDataStorageRetrieveContent("test.txt", (string Content) => { Debug.Log("Returned content: " + Content);`

## Writing Data

# Title Data Storage

Not included yet.