```c#
// Must implement serialization functions; this is how the encryptor serializes the object into bytes
static void Main()
{
    var binaryFormatter = new BinaryFormatter();
    binaryFormatter.Binder = new EncryptionProxySerializationBinder();

    // Create 3 new keys with randomly generated key material
    var keyring = new Keyring();
    keyring.Add("Sensitive Information", AesEncryptionKey.Create(TripleDesEncryptionKey.Create()));
    keyring.Add("Semi-Sensitive Information", TripleDesEncryptionKey.Create());
    keyring.Add("Non-Sensitive Information", TripleDesEncryptionKey.Create());

    using (var keyringExportStream = new FileStream("keyring.dat", FileMode.Create))
    {
        // Export only 2 of the 3 keys we created, for example...
        keyring.ExportToStream(keyringExportStream, "Non-Sensitive Information", "Semi-Sensitive Information");
    }

    using (var keyringImportStream = new FileStream("keyring.dat", FileMode.Open))
    {
        EncryptionManager.Keyring.ImportFromStream(keyringImportStream);
    }

    // Create a new instance of the object you're serializing (class for this is below)
    var proxy = EncryptionManager.Create<DataObjectInstance>();
    proxy.Integer = 12; // this won't work because we only exported 2 of the 3 keys and this is annotated with the third key :)
    proxy.String = "abc";
    proxy.Member = EncryptionManager.Create<InnerObject>();
    proxy.Member.HelloStr = "Hello, world!";

    Console.WriteLine("Before lock: " + proxy.Integer + ", '" + proxy.String + "', '" + proxy.Member.HelloStr + "'");

    // Lock out access to all keys (and clear cached values)
    EncryptionManager.Keyring.Lock();

    // Serialize to a stream
    var msOut = new MemoryStream();
    binaryFormatter.Serialize(msOut, proxy);

    // Rewind and deserialize back to a new object (notice the "as {original type}" here)
    msOut.Seek(0, SeekOrigin.Begin);
    var resultObj = binaryFormatter.Deserialize(msOut) as DataObjectInstance;

    Console.WriteLine("Before unlock: " + resultObj.Integer + ", '" + resultObj.String + "', '" + resultObj.Member.HelloStr + "'");
    EncryptionManager.Keyring.Unlock();
    Console.WriteLine("After unlock: " + resultObj.Integer + ", '" + resultObj.String + "', '" + resultObj.Member.HelloStr + "'");
}
```

#### DataObjectInstance Class
```c#
[Serializable]
[SerializerRedirect(typeof (SerializableAttribute))]
public class DataObjectInstance
{
    public InnerObject Member { get; set; }

    [Encryptable("Sensitive Information")]
    public virtual int Integer { get; set; }

    [Encryptable("Non-Sensitive Information")]
    public virtual string String { get; set; }
}

[Serializable]
[SerializerRedirect(typeof (SerializableAttribute))]
public class InnerObject
{
    [Encryptable("Semi-Sensitive Information")]
    public virtual string HelloStr { get; set; }
}
```