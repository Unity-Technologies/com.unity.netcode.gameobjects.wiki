Object pooling allows the server and client to have pools of gameobject which can be instantiated at runtime. The MLAPI offers a built-in solution for the simplest cases. It has a few limitations:
* Developers are responsible for creating the pools on both ends. If you create a pool on the server, you also have to create it on the clients
* It only resets the position and rotation when you grab an object from the pool. All other data has to manually reset by the developer.
* You have to ensure that they are created in the same order on all ends. This is due to the fact that they get assigned an integer Id that is incrementing.

A pool can be created like this:
```csharp
//create a pool. This will automatically spawn myPoolSize amount of objects. Has to be called on server and client.
NetworkPoolManger.CreatePool("myPoolName", myPoolPrefab, myPoolSize);
//create another pool. This will use the prespawned array of objects. Has to be called on server and client
NetworkPoolManger.CreatePool("myOtherPoolName", myPoolObjectArray);
//spawn object from pool
NetworkPoolManager.SpawnPoolObject("myPoolName", Vector3.zero, Quaternion.identity);
//destroy object in pool.
NetworkPoolManager.DestroyPoolObject(myGameObject);
```