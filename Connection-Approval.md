![](https://i.imgur.com/d0amtqs.png)
During every new connection the MLAPI performs a handshake on top of the one(s) done by the LLAPI. This is to ensure that the NetworkingConfiguration's match up between the Client and Server. In the NetworkingConfiguration you can specify to enable ConnectionApproval. 
```csharp
NetworkingConfiguration config = new NetworkingConfiguration()
{
    Address = "127.0.0.1",
    Port = 7777,
    ConnectionApproval = true
}
```
However, when ConnectionApproval is true (default false) you are also required to provide a callback where you put your approval logic inside. (Server only) Example:
```csharp
private void Setup() 
{
    NetworkingConfiguration config = new NetworkingConfiguration()
    {
        Address = "127.0.0.1",
        Port = 7777,
        ConnectionApproval = true,
        ConnectionApprovalCallback = ApprovalCheck
    }
    NetworkingManager.singleton.StartHost(config);
}

private void ApprovalCheck(byte[] connectionData, int connectionId, Action<int, bool> callback)
{
    //Your logic here
    bool approve = false;
    //If approve is true, the connection gets added. If it's false. The client gets disconnected
    callback(connectionId, approve);
}
```
## Connection data
The connectionData parameter is any custom data of your choice that the client should send to the server. Usually, this should be some sort of ticket, room password or similar that will decide if a connection should be approved or not. The connectionData is specified on the Client side in the NetworkingConfiguration supplied when connecting. Example:
```csharp
NetworkingConfiguration config = new NetworkingConfiguration()
{
    Address = "127.0.0.1",
    Port = 7777,
    ConnectionApproval = true,
    ConnectionData = System.Text.Encoding.ASCII.GetBytes("room password")
}
NetworkingManager.singleton.StartClient(config);
```
The ConnectionData will then be passed to the server and it will decide if the client will be approved or not.

#### Note
_Currently, the ConnectionData is unencrypted. As can be seen on the Planned Features, encryption is on the TODO. In Mono, the ECDiffieHellman classes are not yet implemented. Once I find a good Diffie Hellman implementation, encryption will be finished. All the other classes such as RSA and AES are implemented in Mono. If you know any implementations of DiffieHellman for Mono that uses the MIT licence or similar. Please open an issue on GitHub_