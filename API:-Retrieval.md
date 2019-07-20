The retrieval API can be used to simplify and secure server-client communication. It provided a set of powerful methods to create, retrieve and yield for Remotes. As of this moment, the following instances can be created using this API:

* [RemoteEvent](https://developer.roblox.com/en-us/api-reference/class/RemoteEvent)
* [RemoteFunction](https://developer.roblox.com/en-us/api-reference/class/RemoteFunction)
* [BindableEvent](https://developer.roblox.com/en-us/api-reference/class/BindableEvent)
* [BindableFunction](https://developer.roblox.com/en-us/api-reference/class/BindableFunction)

## Functions

All methods are called using the name, directly followed by the name of the class you're attempting to create. If you were attempting to use the [Get](#) method with the class [`RemoteEvent`](https://developer.roblox.com/en-us/api-reference/class/RemoteEvent), you would invoke the method using:

```lua
local MyRemoteEvent = Overture:GetRemoteEvent(...)
```

### [Variant](https://developer.roblox.com/api-reference/type/Variant) Get([string](https://developer.roblox.com/api-reference/type/string) InstanceName)

This method is the basis of the Retrieval API. The Get method will return the desired class once it has been created with the provided name `InstanceName`. The method will only create the desired class if it was invoked from the server; when invoked from the client, this method will yield until such time as the requested object is created.

### [Variant](https://developer.roblox.com/api-reference/type/Variant) WaitFor([string](https://developer.roblox.com/api-reference/type/string) InstanceName)

This method works in the same way as the Get method when the latter is invoked from the client. When this method is invoked, it will yield until such time as the request class instance with the name `InstanceName` is created.

This can be useful when you want to guarantee another server script creates and operates on the instance before any other, or when you require a script not to run unless a particular instance has been created by it.

### [Variant](https://developer.roblox.com/api-reference/type/Variant) GetLocal([string](https://developer.roblox.com/api-reference/type/string) InstanceName)

This method works in the same way as the Get method when the latter is invoked from the server. When this method is invoked, if the instance of the requested class with the provided name `InstanceName` does not yet exit, it will be created, regardless of whether the server or the client is making the request.

This can be useful when creating `BindableEvents`/`BindableFunctions` meant to be used by the client to communicate with itself.