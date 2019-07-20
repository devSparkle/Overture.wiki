The core of Overture revolves around the management of libraries.

In Overture, a library is any [ModuleScript](https://developer.roblox.com/en-us/api-reference/class/ModuleScript) which is tagged with the [CollectionService](https://developer.roblox.com/en-us/api-reference/class/CollectionService) `oLibrary` tag. **Overture will make no effort to replicate a library unless you instruct it to**, so remember to ensure that it is accessible to both the server and the client; when this behavior is desired. There's further information below on how Overture can help you achieve this.

## CollectionService Tags

### oLibrary

This tag identifies a ModuleScript which can be required using Overture through `LoadLibrary` and similar functions. ModuleScripts without this tag will simply be ignored by Overture. **Do not use this tag on anything other than ModuleScripts, as this behavior is undefined!**

### ForceReplicate

This tag, when used in conjunction with a library, will parent said library to an Overture libraries folder under ReplicatedStorage. This allows one to designate libraries which should be made available to the client, without having to keep your source code under several different folders.