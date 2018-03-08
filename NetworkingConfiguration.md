![](https://i.imgur.com/m9iGuS9.png)
The NetworkingConfiguration is a class that is required to start a Client, Server or a Host. The fields it takes are (In case I forget to update and you want the updated version. Check the source)

### ProtocolVersion (optional, default = 0)
This is an unsigned 16-bit integer (2 bytes). It can be used for versioning. This integer is sent automatically during the MLAPI handshake. If the integer does not match between the Client and the Server the connection will be rejected. (The integer is sent from Client to Server and the check is done on the Server)
### Channels (optional, default = new Dictionary<string, QosType>)
This is a dictionary where the key is any string that will identify your channels. As an example, you might have a channel called "Damage" which will be of QosType AllCostDelivery. If you simply specify the channel "Damage" when sending messages. The AllCostDelivery will then be used. **The string is just there to abstract the use of channels and will not affect performance**
### MessageTypes (optional, default = new List<string>())
This is a string list that will be used for the MLAPI to decide which message handlers to map the message to. **Internally the string is mapped to an unsigned 16-bit integer (2 bytes) and thus long message names does not waste bandwidth.**
### PassthroughMessageTypes (optional, new List<string>())
This is the messageTypes that are allowed to be used as a passthrough message. These message types are to be treated with care. The server doesn't verify the content of the message. Only the sender.
###RegisteredScenes (optional, new List<string>())
The scene names that are "registered" for switching. A server can request clients to switch to any of these scenes at any time.
### MessageBufferSize (optional, default = 65535)
This is the byte size of the internal receive buffer used to transfer data between the Transport layer and the MLAPI. Messages cannot be larger than this value. I recommend leaving it at its default value. **The MLAPI will only allocate this buffer once**
### MaxMessagesPerFrame (optional, default = 150)
This is the maximum amount of network messages that should be processed every frame. This prevents freezes. If the number is negative the MLAPI will have no limit of MessagesPerFrame. **If you run a Server and have limited its framerate to for example 64 frames per second and you have 1 max message per frame. If you then have 65 clients all sending 1 message per second the server will receive more messages than it processes. Thus filling the buffer and eventually the Transport queue will be filled and messages will be dropped.**
### MaxConnections (optional, default = 100)
The maximum amount of connections (clients) the Transport can handle.
### Port (optional, default = 7777)
The port the socket will be listening on. This is only used for Host / Server mode. For Client, a random port will be picked by the OS.
### Address (optional, default = 127.0.0.1)
The address to connect to when starting as Client.
### ClientConnectionBufferTimeout (optional, default = 10)
The number of seconds to give a client to provide its handshake. If you have ConnectionApproval turned on and you are using an external connection or similar to determine the approval of a client. Please also keep that in mind. If this is set to 10 seconds, and a client takes one second to provide its handshake but your approval logic takes 10 seconds to determine the approval. The connection will time out. (Planned to be changed to only count the handshake time)
### ConnectionApproval (optional, default = false)
If set to true, the server will have to register a ConnectionApprovalCallback and the client can set the ConnectionData buffer. If false, the connection will be approved as soon as the handshake succeeds.
### ConnectionApprovalCallback (not optional if ConnectionApproval is true and you run as Server)
A method that takes a byte[] (client data), a integer (clientId) and a Action<int, bool>. The method should invoke the action with the integer provided (clientId) and a bool deciding if it should get accepted or denied (true = accepted, false = denied)
### ConnectionData (optional, default = null)
The custom data sent from Client to Server if ConnectionApproval is turned on. This doesn't have to be set if ConnectionApproval is turned on. If for example you only use ConnectonApproval to deny players from joining midgame, this could be left empty. 
### SecondsHistory (optional, default = 5)
The number of seconds the LagCompensation system will keep a history of a objects movements. Increasing this will increase memory usage on the server. More than one second is often not neccecary.
### HandleObjectSpawning (optional, default = true)
**Currently not very tested with this off, but should work fine**. This decides if the MLAPI should handle Player and Object spawning for you.
### CompressMessages (optional, default = false)
Currently does nothing.
### EncryptMessages (optional, default = false)
Currently does nothing.
### AllowPassthroughMessage (optional, default = true)
Enables MessageTypes in PassthroughMessageTypes to be sent from Client to Client.
### PassthroughMessageTypes (optional, default = new List<string>())
A list of messageTypes that is allowed to be sent between Clients.
### EnableSceneSwitching (optional, default = false)
This enables scene switching.
### UseLegacyChannel (optional, default = false)
If enabled, the MLAPI will communicate via the ReliableSequenced channel, otherwise it will use the ReliableFragmentedSequenced channel. The ReliableFragmentedSequenced does not exist in older versions of Unity.

## Config mismatch
During the initial handshake, a SHA256 checksum of certain fields of the config is sent over (256 bit / 32 bytes). This is to ensure that some fields that need to match between the client and server do so. The fields that need to be same between Clients and Server are:
* ProtocolVersion
* Channels (both the name and QosType has to match)
* RegisteredScenes
* MessageTypes
* HandleObjectSpawning
* CompressMessages
* EncryptMessages 
* AllowPassthroughMessages
* PassthroughMessageTypes
* EnableSceneSwitching
