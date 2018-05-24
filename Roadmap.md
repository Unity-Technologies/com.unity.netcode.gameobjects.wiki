![](https://i.imgur.com/d0amtqs.png)
The MLAPI roadmap is where features that are planned are listed. They are not guaranteed to be implemented. But they are at least considered to be added. If you need ETA's or have any other questions, feel free to open an issue on GitHub.

### ~~Command & RPC attribute alternatives~~
_This was implemented in v1.0.3_

~~The MLAPI's messaging is more advanced than the Unity HLAPI's Command & RPC messaging system. However, the Command & RPC attributes can be handy for convenience and for porting the project. The plan is to include MLAPI equivalents. Since we don't have a weaver you won't be able to invoke them straight away. Instead, the plan is to have an alternative to the Send methods called something like "RemoteExecute" with the parameter of a string. You can then invoke it and give it a MessageType as the parameter, the MLAPI will then invoke methods with a matching name and attribute. For compatibility, the MLAPI will automatically enforce authority and targeting just like the HLAPI does automatically, but are optional by default in the MLAPI.~~

### Client predicted SyncedVars
This feature is an additional option to SyncedVars. If clientPrediction is turned on, the client can edit SyncedVars. Once a client does that, the change will be sent to the server. The User will then get a callback invoke where they can decide if the change is legitimate or not. If yes, the server will replicate it to everyone else like a normal SyncedVar, if it decides it's not a valid change. It will tell the client to revert the change. This is suited for things like ammunition where you want clients to be able to instantly get their UI updated but for the server to still do checks to make sure you haven't added any ammo.

### Client predicted object spawning
This feature is well suited for things like projectiles spawned by a client. It will work similarly to Client predicted SyncedVars. A client can spawn objects, the spawned request will then be handed over to the server who can then decide if the spawned request was legitimate. If it decides yes, it will replicate the object to the other clients. Otherwise, it will tell the client to destroy it again.

### Run without Unity
The ability to run the MLAPI without Unity. This would allow for lightweight servers.


### ~~CI autobuilt DLL's from master branch~~
~~This is currently being worked on (7th May 2018), the current problem is that we depend on the UnityEngine.dll
The licencing allows you to freely distribute "runtime portions" of Unity "solely as embedded or incorporated into your Project Content" where "Project Content" is defined as "games, applications, software or other content that you develop with the Unity Software". This is where the MLAPI falls short. The MLAPI is not created using the Unity software, thus the current licencing does not allow for the UnityEngine.dll to be distributed to the CI server by me.~~

~~See 2.1 for restrictions https://unity3d.com/legal/terms-of-service/software#section-2-restrictions~~

~~See 8.5 for "Project Content" definition https://unity3d.com/legal/terms-of-service/software#section-8-definitions~~

### ~~SpawnPlayerObject API~~
A method to Spawn a player object to a client that currently has no player object.
### ChangePlayerObject API
A method to change the current player object from the current player object to a spawned object
### DestroyPlayerObject API
A method to destroy the current player object
### ~~Per Player Prefab~~
### ~~Object UnSpawn~~
### ~~Spawn Payload~~
### Test Lib With Disabled Components
(Components as in HandleObjectSpawn, Scene Management etc)
### Complex Observer Example
### Update Protocol Spec
### Host Migration
### Change Default Transport
The UNET Transport is not reliable. It has weird quirks. Timeouts are for example not considered a DisconnectEvent but rather an error. A different transport that is more reliable should be chosen. Lidgren, LiteNetLib or ENet is what will probably be replacing UNET.
# Code Weaver
Certain runtime reflection operations are heavy, especially the ones that come with object boxing. The SyncedVar system is mostly affected by this. An approach similar to the HLAPI is prefered. https://blogs.unity3d.com/2014/05/29/unet-syncvar/