![](https://i.imgur.com/d0amtqs.png)
To spawn an object. Make sure the object is in the spawnable prefabs array. Then simply instantiate the object. And 
invoke the spawn method on the NetworkedObject component that should be attached to the prefab. This should only be done on the server as the object will automatically replicate on the other clients.