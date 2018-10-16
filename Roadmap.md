![](https://i.imgur.com/d0amtqs.png)
The MLAPI roadmap is where features that are planned are listed. They are not guaranteed to be implemented. But they are at least considered to be added. If you need ETA's or have any other questions, feel free to open an issue on GitHub.

### Client predicted object spawning
This feature is well suited for things like projectiles spawned by a client. It will work similarly to Client predicted SyncedVars. A client can spawn objects, the spawned request will then be handed over to the server who can then decide if the spawned request was legitimate. If it decides yes, it will replicate the object to the other clients. Otherwise, it will tell the client to destroy it again.

### Run without Unity
The ability to run the MLAPI without Unity. This would allow for lightweight servers.
### ChangePlayerObject API
A method to change the current player object from the current player object to a spawned object
### DestroyPlayerObject API
A method to destroy the current player object
### Update Protocol Spec
### Host Migration
### Code Weaver
Certain runtime reflection operations are heavy, especially the ones that come with object boxing. The SyncedVar system is mostly affected by this. An approach similar to the HLAPI is prefered. https://blogs.unity3d.com/2014/05/29/unet-syncvar/