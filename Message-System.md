![](https://i.imgur.com/d0amtqs.png)
At the core of any networked game is sending messages between Server and Client. The MLAPI uses "messageTypes" that can be registered in the NetworkingManager. Every script that you want to use message sending and/or SyncedVars needs to inherit NetworkedBehaviour instead of MonoBehaviour. Each NetworkedBehaviour needs to be the child of or be on a NetworkedObject. This is a gameObject with a NetworkedObject component. 

To Send a message you can use the Send overloads. There are many of them for different purposes. All overloads has a "standard" version which get's invoked on every listener and a "target" version. Targeted messages are most commonly used. For more information. See [Targeted Messages](https://github.com/TwoTenPvP/MLAPI/wiki/Targeted-Messages).

In order to receive a message, you need to register a message handler. This can be done like this on any script that inherit NetworkedBehaviour. It should be called in the NetworkStart method preferably to ensure it gets registered before any messages come through.
```csharp
private override void NetworkStart()
{
    if (isServer)
        RegisterMessageHandler("MyCustomMessageName", OnReceiveMyCustomMessage);
}

private void OnReceiveMyCustomMessage(uint clientId, byte[] data)
{
    //Do something when we get a message. Since we only registered on the server. 
    //We will only get this message if we are server.
}
```
Incase you need to manually deregister a message handler at a later point. RegisterMessageHandler returns a integer that you can later use to deregister the message handler. 
```csharp
int handlerId = RegisterMessageHandler("MyCustomMessageName", OnReceiveMyCustomMessage);
DeregisterMessageHandler("MyCustomMessageName", handlerId);
```

It's worth noting that you rarley need to deregister the message handler yourself. It's handled by the MLAPI automatically when objects are destroyed etc. But if you manually need to do it, you can. The exception is when registering message handlers on non NetworkedBehaviour's, those always have to be deregistered.