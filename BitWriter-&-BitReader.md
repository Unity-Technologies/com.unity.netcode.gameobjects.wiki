![](https://i.imgur.com/d0amtqs.png)
Internally, the MLAPI used the BinaryReader & BinaryWriter up until and including version v1.0.0. They have since been replaced by the BitWriter and BitReader originally written by [Gabriel Tofvesson](https://github.com/GabrielTofvesson) for the MLAPI and use in his own projects. It has many techniques to make the size significantly smaller, but it is a bit slower than the standard Binary version.

From testing, the BitWriter usually produces an output that is 5.7 times smaller than the Binary version but is a few times slower as a result (usually about 5.5 times slower). The techniques it uses are these:

* Every signed integer type, short, int, long etc gets encoded as an unsigned version using ZigZag encoding used in the [Protobuf protocol](https://developers.google.com/protocol-buffers/docs/encoding)
* BitWriter uses a VarInt implementation wherein the first byte is either the value of the int, used to derive the value of the int, or a header that declares the amount of trailing bytes to be read. Taken from [SQLite](http://sqlite.org/src4/doc/trunk/www/varint.wiki) (Since every signed int gets converted to unsigned, thus signed also gets encoded to varint)
* When calling the Write methods, no data is written. They are simply added to an internal array. The actual serialization is only happening when you call Finalize.

The BitWriter has to be disposed. Make sure to use "using" clause when using the BitWriter. If you have more than 10 non disposed BitWriters, the ones created after the 10th are going to be significantly slower when calling the Write methods.

The BitWriter & BitReader is also available for library users to use and it's strongly suggested for the space savings it offers.

## Sample
```csharp
using (BitWriter writer = BitWriter.Get())
{
    writer.WriteUInt(10U);
    byte[] data = writer.Finalize();

    using (BitReader reader = BitReader.Get(data))
    {
        uint val = reader.ReadUInt();
        //val == 10
    }
}
```