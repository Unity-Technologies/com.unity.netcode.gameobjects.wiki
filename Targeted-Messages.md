![](https://i.imgur.com/m9iGuS9.png)
The Send methods are available in "Target" variants. The normal send methods get invoked on all listeners. This is very often not the behaviour you want. The target variant only get's invoked on the equivalent network object on the receiver. This has a significantly lower overhead as you don't have to invoke the event receiver on every object and it also removes the need for developers to manually perform this check inside the receive callbacks.

_If you have previously worked in the Unity HLAPI. This is how ClientRPC's work. They only get invoked on the object they are called on._

