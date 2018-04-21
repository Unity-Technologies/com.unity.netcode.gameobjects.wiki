![](https://i.imgur.com/d0amtqs.png)
The MLAPI roadmap is where features that are planned are listed. They are not guaranteed to be implemented. But they are at least considered to be added. If you need ETA's or have any other questions, feel free to open an issue on GitHub.

### Command & RPC attribute alternatives
_This was implemented in v1.0.3_

~~The MLAPI's messaging is more advanced than the Unity HLAPI's Command & RPC messaging system. However, the Command & RPC attributes can be handy for convenience and for porting the project. The plan is to include MLAPI equivalents. Since we don't have a weaver you won't be able to invoke them straight away. Instead, the plan is to have an alternative to the Send methods called something like "RemoteExecute" with the parameter of a string. You can then invoke it and give it a MessageType as the parameter, the MLAPI will then invoke methods with a matching name and attribute. For compatibility, the MLAPI will automatically enforce authority and targeting just like the HLAPI does automatically, but are optional by default in the MLAPI.~~

### Client predicted SyncedVars
This feature is an additional option to SyncedVars. If clientPrediction is turned on, the client can edit SyncedVars. Once a client does that, the change will be sent to the server. The User will then get a callback invoke where they can decide if the change is legitimate or not. If yes, the server will replicate it to everyone else like a normal SyncedVar, if it decides it's not a valid change. It will tell the client to revert the change. This is suited for things like ammunition where you want clients to be able to instantly get their UI updated but for the server to still do checks to make sure you haven't added any ammo.

### Client predicted object spawning
This feature is well suited for things like projectiles spawned by a client. It will work similarly to Client predicted SyncedVars. A client can spawn objects, the spawned request will then be handed over to the server who can then decide if the spawned request was legitimate. If it decides yes, it will replicate the object to the other clients. Otherwise, it will tell the client to destroy it again.