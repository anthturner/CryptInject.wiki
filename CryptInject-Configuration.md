### Configuration
When preloading types, or when creating new proxies, the developer can pass a custom configuration to the proxy host. This applies only the first time the type being wrapped is seen. Subsequent calls to Create() (on the same object type) with configuration objects provided will use the original configuration given. This configuration can specify the following behaviors:
* **ProxySerializeFunction** - This event allows the developer to specify an alternate serialization strategy when encrypting objects. The default behavior is to use BinaryFormatter.
* **ProxyDeserializeFunction** - This event allows the developer to specify an alternate deserialization strategy when decrypting objects. The default behavior is to use BinaryFormatter.
* **ThrowExceptionOnAccessorFailure** - The default behavior is to return null (or default(T) where appropriate) if a value cannot be accessed. If this is set to true, an UnauthorizedAccessException will be thrown instead, for either a decryption failure or an instance where the required key is not loaded.
* **ThrowExceptionOnMutatorFailure** - The default behavior is to do nothing if a value cannot be changed. If this is set to true, an UnauthorizedAccessException will be thrown instead, for either an encryption failure or an instance where the required key is not loaded.

### EncryptionKey
All cryptographic wrappers inherit from EncryptionKey. If a developer wants to write their own cryptographic routines, it is necessary to extend this class.

The Key property is passed to the Encrypt and Decrypt method from the underlying library on demand; it is stored in protected memory and access to this secure information is managed by the library.

The State property is retained for when keys are being imported and exported, so any additional settings can be serialized and persisted by the developer of the cipher routine when managing keyrings.

It is advised that when developers create new key-based cryptography (instead of certificate-based), they provide a static "Create" method to generate cryptographically safe keys and initialization vectors.

### SerializerRedirect Attribute
The SerializerRedirect attribute is used on classes and properties to apply attributes to the proxy items. This is used to be able to add **constructorless** attributes like DataMember or Serializable to elements in the backing class to enable serialization of encrypted property stores.
```c#
// Example of SerializerRedirect -- This adds [DataMember] to the encrypted backing field for the "Integer" property.
[SerializerRedirect(typeof (DataMemberAttribute))]
public virtual int Integer { get; set; }
```