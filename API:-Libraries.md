The core of Overture revolves around the management of libraries.

In Overture, a library is any [ModuleScript](https://developer.roblox.com/en-us/api-reference/class/ModuleScript) which is tagged with the [CollectionService](https://developer.roblox.com/en-us/api-reference/class/CollectionService) [`oLibrary`](https://github.com/devSparkle/Overture/wiki/API%3A-Libraries/_edit#olibrary) tag. **Overture will make no effort to replicate a library unless you instruct it to**, so remember to ensure that it is accessible to both the server and the client; when this behavior is desired. There's further information below on how Overture can help you achieve this.

> Remember, all library names in Overture **must** be unique!

## CollectionService Tags

### oLibrary

This tag identifies a ModuleScript which can be required using Overture through `LoadLibrary` and similar functions. ModuleScripts without this tag will simply be ignored by Overture. **Do not use this tag on anything other than ModuleScripts, as this behavior is undefined!**

### ForceReplicate

This tag, when used in conjunction with a library, will parent said library to an Overture libraries folder under ReplicatedStorage. This allows one to designate libraries which should be made available to the client, without having to keep your source code under several different folders.

## Functions

> Remember, all methods in Overture pass `self` as the first parameter. You should use the following format:
```lua
Overture:MethodName(Argument, ...)
```

### [Variant](https://developer.roblox.com/api-reference/type/Variant) LoadLibrary ([string](https://developer.roblox.com/api-reference/type/string) LibraryName)

This function will search for the library in Overture's cache. If it finds the ModuleScript with the name `LibraryName`, it will return the equivalent of:
```lua
require(ModuleScript)
```

Should it not find the desired library, its behavior will adapt depending on whether Overture was required from the Server or the Client. 

In the event that Overture was been required from the Server, an error will be thrown indicating the desired library does not exist. Otherwise, if Overture was invoked from the Client, it will infinitely yield until such time as a library with the provided name `LibraryName` is detected by Overture. This behavior ensures that the library will always load on the client, as long as it eventually replicates; regardless of how long it takes for the server to replicate it.