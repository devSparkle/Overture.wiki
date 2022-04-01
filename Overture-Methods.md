## `:LoadLibrary(Index: string): require()`

Finds and requires a `Module` Instance by its `Module.Name` property. To be included in the search, a `Module` Instance must be tagged with a `oModule` tag.

The behaviour of this function differs between the server and the client. In the server, if no module is found with the name provided in `Index`, an error is thrown. This is because **modules are expected to be tagged before runtime**. In the client, if no module is found in the initial search, the function will yield until a module with a matching name is added, tagged, or replicated.

This function makes use of coroutines and Roblox's task library to yield its own thread. This eliminates the processing implications of periodically polling every time a module is not yet present in the client, and speeds up the process of requiring a library once it is replicated.


## `:LoadLibraryOnClient(Index: string): require() | nil`

Functions identically to the method `:LoadLibrary(...)`, but will return `nil` when called on the server.


## `:LoadLibraryOnServer(Index: string): require() | nil`

Functions identically to the method `:LoadLibrary(...)`, but will return `nil` when called on the client.


## `:Get(InstanceClass: string, InstanceName: string): InstanceClass`




## `:GetLocal(InstanceClass: string, InstanceName: string): InstanceClass`

This function has the same behaviour as the `Overture:Get(...)` method, but always uses the server behaviour, even when called on the client. Note that instances created by this function in the client will not replicate to the server, or other clients.

This function can be particularly useful to create and manage `BindableEvent` and `BindableFunction` instances for client-side communication.


## `:WaitFor(InstanceClass: string, InstanceName: string): InstanceClass`

This function has the same behaviour as the `Overture:Get(...)` method, but always uses the client behaviour, even when called on the server.