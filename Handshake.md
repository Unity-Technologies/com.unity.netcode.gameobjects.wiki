![](https://i.imgur.com/d0amtqs.png)
_**This page is not done**_


During every connection, the MLAPI does a handshake. The handshake serves a few different purposes.
* It allows for connection approval
* It allows for versioning. I.E prevent different versions from talking to each ither
* Encryption keys are created with a diffie hellman key exchange
* ConnectionConfig's are verified

If the handshake doesn't complete within the Timeout time specified in the NetworkedConfiguration, the connection will be closed.

### The flow
#### First handshake message 
Client sends the first handshake message.
The size of this message depends on a few settings.
The base size is **32 bytes**. This is just a SHA256 hash of the NetworkingConfiguration.

However, if certain options are turned on. Additional data is sent

* ConnectionApproval adds 2 bytes + the size of the ConnectionData. The two bytes is a ushort of the length of the data.
* EnableEncryption adds 2 bytes + the size of the public diffie hellman key. The two bytes is a ushort of the length of the public key.

#### Second message
Once the first handshake is received on the server. It verifies that the NetworkingConfiguration is valid. If it is, it also verifies the ConnectionData if applicable. 

Server responds with the second part of the handshake. It contains this: