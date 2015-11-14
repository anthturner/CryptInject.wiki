Using encrypted objects over WCF is simple. Simply follow the same procedure as you would for whichever serializer is being used (most commonly, DataContractSerializer). The included example uses this serializer with a BasicHttpBinding.

In all DataContract classes that will have encrypted members, you must put the below code. When WCF deserializes the object, it will call the Relink() method in order to regenerate the encrypted proxy for use in the server or client application.
```c#
[OnDeserializing]
void OnDeserializing(StreamingContext c)
{
    this.Relink();
}
```

It is also necessary to define a KnownTypes handler in order to provide the proxy type to the serializer. Below is an example of how to define this. It enumerates all loaded Types that have a property with [Encryptable] specified, then generates a list of the encrypted proxies for those classes.
```c#
public class KnownTypesProvider
{
    public static IEnumerable<Type> GetKnownTypes(ICustomAttributeProvider provider)
    {
        var list = new List<Type>();
        var encryptableTypes = CryptInject.DataWrapperExtensions.GetAllEncryptableTypes();
        foreach (var type in encryptableTypes)
        {
            list.Add(type.GetEncryptedType() ?? Activator.CreateInstance(type).AsEncrypted().GetType());
        }
        return list;
    }
}
```