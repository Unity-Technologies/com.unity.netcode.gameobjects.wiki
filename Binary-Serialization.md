![](https://i.imgur.com/d0amtqs.png)
The MLAPI has a built-in binary serializer that serializes and supported fields in structs or classes.
The serializer comes from [this](https://github.com/TwoTenPvP/ReflectionBinarySerializer) repository.

The serializer is very simplistic, it doesn't compact the binary form or anything similar.
Usage is simple.
```csharp
byte[] binary = BinarySerializer.Serialize<MyClass>(myClass);
MyClass myClass = BinarySerializer.Deserialize<MyClass>(binary);
```


The supported data types and their sizes are listed below

|Type|Size (bytes)|
|---|---|
|Bool|1|
|Byte|1|
|Char|2|
|Double|8|
|Single (float)|4|
|Decimal|16|
|Int/Int32|4|
|Long/Int64|8|
|Sbyte|1|
|Short/Int16|2|
|UInt/UInt32|4|
|ULong/UInt64|8|
|UShort/UInt16|2|
|String|UTF-8 size + 2 bytes for size encoding|
|Byte[]|Byte count + 2 bytes for size encoding|

