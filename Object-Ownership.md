![](https://i.imgur.com/d0amtqs.png)
The MLAPI allows users to make objects "owned" by clients. This feature has no impact on the library and is only a convenience for library users. (The exception is the Prototype components as they are on the same "level" as user code).

Giving ownership of an object can be done like this
```csharp
NetworkedObject myNetObject = GetComponent<NetworkedObject>().ChangeOwnership(clientId);
```
The default behavior is that an object is owned by the server. To give ownership back to the server, you can use the RemoveOwnership call.

```csharp
NetworkedObject myNetObject = GetComponent<NetworkedObject>().RemoveOwnership();
```

When you are owner of an object. You can check for ``isOwner`` in any NetworkedBehaviour, similar to how player objects can do ``isLocalPlayer``

## Object destruction
When a client disconnects. All objects owned by that client will be destroyed. If you don't want that. (Ex. if you want the objects to be dropped), you can remove ownership just before they are destroyed.


Simply remove the ownership in the OnDestroy method on the player object that owns the object and remove ownership there. That will be handled before the owned object is destroyed.