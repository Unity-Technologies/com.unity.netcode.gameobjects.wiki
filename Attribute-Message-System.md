![](https://i.imgur.com/d0amtqs.png)
## This documentation is outdated.
The MLAPI has an alternative messaging system very similar to the HLAPI. **This messaging system is not recommended, it's less efficient and imposes more restrictions than the normal messaging system. It's only purpose is to allow for quick conversion from the HLAPI to the MLAPI.**

If you have a Unity HLAPI project that uses Command, Rpc and TargetRpc attributes. Here is how you can quickly transfer to the MLAPI attribute message system.

Any methods can be the same, you can keep the ClientRpc, TargetRpc and Command attributes as long as you change the namespace from the Unet one to the MLAPI. However, since the MLAPI doesn't have any code weaver you have to invoke it slightly differently.

Here is an example:
```csharp
//This is how you invoke the Rpc in the MLAPI. 
//Note that it still supports parameters as long as they are of a supported type. 
//See the SyncedVar wiki to see the supported types.
InvokeClientRpc("RpcExample", planeMaterial.color.r, planeMaterial.color.g, planeMaterial.color.b);

[ClientRpc]
private void RpcExample(float r, float g, float b)
{
    //Runs on client
}
```

Worth noting is that the authority checks etc is automatically enforced for you to fully replicate the HLAPI's behaviour. The method names do not have to be registered as message types.