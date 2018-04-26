![](https://i.imgur.com/d0amtqs.png)
Here you can find general tips for optimizing your the MLAPI.
## General
* Avoid Command, Rpc and TargetRpc. This messaging system only exists to allow for an easy switch between the MLAPI and the HLAPI, they are inefficient and not looked after.
* Use the BitReader / BitWriter overloads where ever possible. If the MLAPI offers overloads for a method with both a byte[] and a BitReader or Writer, always try to prefer to utilize the Writer/Reader one. Internally the MLAPI will wrap a reader or writer around the array anyways which means that if you are using a writer or reader to craft the array in the first place, you can get big savings by giving that instead of the array.
## SyncedVars
* Each NetworkedBehaviour has a syncDelay. Settings this to a negative value is good for syncedVars that are not designed to be updated outside of the initial Spawn.
* Give thought to the syncDelay. The delay specifies how often to mark objects dirty and also send delay, this can have a big impact if you are using many objects with syncedVars, or just many syncedVars in general.
## BitReader & BitWriter
#### Performance
* Before writing large data, such as byte arrays. It's recommended to call WriteAlignBits() on the reader. This will align the bits to whole bytes to make reading easier. To use this you also have to call SkipPadded on the reader.
* BitWriter has by default 10 instances in it's pool, this is to allow for nesting of writers. Make sure to dispose all Writers, as any writers created above those 10 in the pool will be thrown to the GC after they are disposed, rather than going into the pool. This is to prevent the pool from going as each BitWriter has a growing List. The Reader on the other hand puts every instance into the pool once it's disposed. Thus you have to dispose your readers to prevent the pool from growing and to make the reader let go of the referene to your byte array to allow it to be grabbed by the GC if needed.
* Use the non alloc versions of the BitReader ReadArray calls where possible and pass your own buffer. The Reader will return the size of the data it was supposed to read, which might not be what it wrote to the buffer if the buffer was too small.
## Encryption
* Avoid using encryption where possible, internally the MLAPI will allocate byte arrays used for decrypting and pass as readers.

