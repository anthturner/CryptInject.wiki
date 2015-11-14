```c#
static void Main(string[] args)
{
	// Create 3 new keys with randomly generated key material
	Keyring.GlobalKeyring.Add("Sensitive Information", AesEncryptionKey.Create(TripleDesEncryptionKey.Create()));
	Keyring.GlobalKeyring.Add("Semi-Sensitive Information", TripleDesEncryptionKey.Create());
	Keyring.GlobalKeyring.Add("Non-Sensitive Information", TripleDesEncryptionKey.Create());

	using (var keyringExportStream = new FileStream("keyring.dat", FileMode.Create))
	{
		// Export only 2 of the 3 keys we created, for example...
		Keyring.GlobalKeyring.ExportToStream(keyringExportStream, "Non-Sensitive Information", "Semi-Sensitive Information");
	}

	using (var keyringImportStream = new FileStream("keyring.dat", FileMode.Open))
	{
		Keyring.GlobalKeyring.ImportFromStream(keyringImportStream);
	}

	// Create a new instance of the object you're serializing (class for this is below)
	var proxy = new DataObjectInstance().AsEncrypted();
	var proxyDc = new DataObjectInstanceContract().AsEncrypted();
	proxy.Integer = 12;
	proxy.String = "abc";

	// Do the same for the DataContract-annotated type
	proxyDc.Integer = 12;
	proxyDc.String = "abc";

	Console.WriteLine("Before lock: " + proxy.Integer + ", '" + proxy.String + "'");

	// Lock out access to all keys (and clear cached values)
	Keyring.GlobalKeyring.Lock();

	var bfProxy = TestBinaryFormatter(proxy);
	var dcProxy = TestDataContractSerializer(proxyDc);
	var jsonProxy = TestJsonSerializer(proxy);

	Console.WriteLine("Before unlock: " + proxy.Integer + ", '" + proxy.String + "'");
	Keyring.GlobalKeyring.Unlock();
	Console.WriteLine("After unlock (BinaryFormatter): " + bfProxy.Integer + ", '" + bfProxy.String + "'");
	Console.WriteLine("After unlock (DataContract): " + dcProxy.Integer + ", '" + dcProxy.String + "'");
	Console.WriteLine("After unlock (JSON): " + jsonProxy.Integer + ", '" + jsonProxy.String + "'");

	Console.ReadLine();
}

private static T TestBinaryFormatter<T>(T obj)
{
	var memoryStream = new MemoryStream();
	var binaryFormatter = new BinaryFormatter();
	binaryFormatter.Serialize(memoryStream, obj);

	memoryStream.Seek(0, SeekOrigin.Begin); // rewind

	binaryFormatter = new BinaryFormatter();
	return (T)binaryFormatter.Deserialize(memoryStream);
}

private static T TestDataContractSerializer<T>(T obj) where T : class
{
	var memoryStream = new MemoryStream();
	var dc = new DataContractSerializer(obj.GetType(), obj.GetKnownTypes());
	dc.WriteObject(memoryStream, obj);

	memoryStream.Seek(0, SeekOrigin.Begin); // rewind

	return (T)dc.ReadObject(memoryStream);
}

private static T TestJsonSerializer<T>(T obj)
{
	var jsonStr = JsonConvert.SerializeObject(obj, new JsonSerializerSettings() { TypeNameHandling = TypeNameHandling.Auto });
	return (T)JsonConvert.DeserializeObject(jsonStr, typeof(DataObjectInstance).GetEncryptedType(), new JsonSerializerSettings() { TypeNameHandling = TypeNameHandling.Auto });
}
```

#### DataObjectInstance Class
```c#
[Serializable]
[JsonObject]
[SerializerRedirect(typeof(SerializableAttribute))]
public class DataObjectInstance : IDeserializationCallback
{
	[JsonProperty]
	public InnerObject Member { get; set; }

	[SerializerRedirect(typeof(JsonPropertyAttribute))]
	[Encryptable("Sensitive Information")]
	[JsonIgnore]
	public virtual int Integer { get; set; }

	[SerializerRedirect(typeof(JsonPropertyAttribute))]
	[Encryptable("Non-Sensitive Information")]
	[JsonIgnore]
	public virtual string String { get; set; }

	public DataObjectInstance()
	{
		this.Relink();
	}

	[OnDeserializing]
	public void OnDeserializing(StreamingContext c)
	{
		this.Relink();
	}

	[OnDeserialized]
	public void OnDeserialized(StreamingContext c)
	{
		this.Relink();
	}

	public void OnDeserialization(object sender)
	{
		this.Relink();
	}
}

[Serializable]
[JsonObject]
[SerializerRedirect(typeof(SerializableAttribute))]
public class InnerObject
{
	[SerializerRedirect(typeof(JsonPropertyAttribute))]
	[Encryptable("Semi-Sensitive Information")]
	[JsonIgnore]
	public virtual string HelloStr { get; set; }

	public InnerObject()
	{
		this.Relink();
	}

	[OnDeserializing]
	public void OnDeserializing(StreamingContext c)
	{
		this.Relink();
	}
}
```

#### DataObjectInstanceContract Class
```c#
[DataContract]
[SerializerRedirect(typeof(DataContractAttribute))]
public class DataObjectInstanceContract
{
	[SerializerRedirect(typeof(DataMemberAttribute))]
	[Encryptable("Sensitive Information")]
	public virtual int Integer { get; set; }

	[SerializerRedirect(typeof(DataMemberAttribute))]
	[Encryptable("Non-Sensitive Information")]
	public virtual string String { get; set; }

	[OnDeserializing]
	void OnDeserializing(StreamingContext c)
	{
		this.Relink();
	}
}
```