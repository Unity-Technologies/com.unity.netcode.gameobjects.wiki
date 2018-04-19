![](https://i.imgur.com/d0amtqs.png)
SyncedVar's are a really powerful feature in the MLAPI. They originate from the HLAPI and inspiration is taken from there. They do however have fewer limitations in the MLAPI.

Any variable that is marked with the [SyncedVar] attribute and that is a part of a NetworkedBehaviour will be automatically replicated from the Server to Clients. 

### Limitations
* Have no more than 255 SyncedVars per NetworkedBehaviour
_If you are willing to sacrifice another byte of overhead, you can up this limit to 65536. Open an issue if you need this_
* Have no more than 65536 NetworkedBehaviours per NetworkedObject
* SyncedVars can only Sync these types as of now. But new ones can be added super easily. Open an issue if you need a type added.
`
        Bool,
        Byte,
        Double,
        Single,
        Int,
        Long,
        SByte,
        Short,
        UInt,
        ULong,
        UShort,
        String,
        Vector3,
        Vector2,
        Quaternion,	
        BoolArray,
        ByteArray,
        DoubleArray,
        SingleArray,
        IntArray,
        LongArray,
        SByteArray,
        ShortArray,
        UIntArray,
        ULongArray,
        UShortArray,
        StringArray,
        Vector3Array,
        Vector2Array,
        QuaternionArray
`

### Notes
* Quaternion's are sent as the X,Y,Z components of the eulerAngles to save space. (3 floats)
* Vector3's are sent as X,Y,Z (3 floats)
* Vector2's are sent as X,Y (2 floats)
* Arrays have two extra bytes sent once it's synced. They are encoded as varints. 
* Arrays have the whole array is synced and not just the changes.
* Arrays have a size limit of 65536 bytes.
* Arrays are only supported in version v1.0.2 and later with the exception of byte array.

Each NetworkedObject controls the NetworkedBehaviours that's child of it. You can not add, remove or reorder the NetworkedBehaviours of an NetworkedObject. You can however add NetworkedObjects as child of other NetworkedObjects and thus new NetworkedBehaviours can be added. 

**Important note**

The ORDER of the NetworkedBehaviours needs to be the same across all projects (if you use different ones).
The order is the order the NetworkedBehaviours gets reported by the GetComponentsInChildren method. The SyncedVar fields also needs to have the same NAMES. The fields gets sorted by their name.

## Hooks
SyncedVars can have "hooks". This is a method that will get invoked after a syncedVar value has been changed. Simply pass the MethodName of the method to invoke in the attribute.
```csharp
[SyncedVar(hook = "MyMethod")]
```
## Target
_The Target feature is only avalible in versions > v1.0.0_

SyncedVars can be "targeted". This means that the SyncedVar will only be sent to the client that owns a certain object. This will drastically save bandwidth for variables that doesn't need to be synced to everyone. It does however have a performance cost when syncing targeted SyncedVars, this is because two Sync messages has to be created for every NetworkedBehaviour. One for non owners that only contains SyncedVars are not targeted. And one including every dirty field. This cost is however very minor.

Usage:
```csharp
[SyncedVar(target = true)]
```