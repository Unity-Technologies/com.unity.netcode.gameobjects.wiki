![](https://i.imgur.com/d0amtqs.png)
The MLAPI supports custom UDP transports, there are two transports by default. UNET and LiteNetLib. If you are using UNET, you don't need the LiteNetLib dll. You do however need it if you are using the LiteNetLib library. You can also write custom transports.

To do so, you need a class implementing the IUDPTransport interface. The flow works like this

GetSettings gets invoked, you can give it any object.

if Server, RegisterServerListenSocket get's invoked and gives the settings object.

Usually, transports doesn't support support all channel types and event types. Sometimes they have more, in that case you manually have to do translation between them. See the LiteNetLib transport for examples.

In order to use your own transport, you have to set the Transport to "Custom" and set the NetworkConfig NetworkTransport to your own transport. To get started writing transport interfaces, the current implementations for Unet and LiteNetLib are great starting points for learning their flow. If you do write a transport for a well known transport, feel free to open a PR to add it to the default supported.