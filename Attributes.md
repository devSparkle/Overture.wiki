This page documents attributes that can be added to instances handled by Overture to add functionality.

## ForceReplicate: boolean

> Can be applied to: `ModuleScript`
>
> For this attribute to work, the Instance must be tagged with `oLibrary`

When set to `true`, Overture will move the module to ReplicatedStorage on the server, forcing it to be replicated to all clients.

This has the same functionality as the deprecated `ForceReplicate` tag.


## RunsOn: "Player" | "Character"

> Can be applied to: `LocalScript`, `Script`
>
> For this attribute to work, the Instance must be tagged with `oHandled`

When set to `"Player"`, this will clone a LocalScript to `Player.PlayerScripts`, as if it had been parented to `StarterPlayerScripts`. Due to Roblox limitations, this attribute can only be configured in a `LocalScript` Instance.

When set to `Character`, this will clone a Script or LocalScript to a Player's character, as if it had been parented to `StarterPlayerScripts`.