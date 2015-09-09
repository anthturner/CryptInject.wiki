### SerializerRedirect Attribute
The SerializerRedirect attribute is used on classes and properties to apply attributes to the proxy items. This is used to be able to add **constructorless** attributes like DataMember or Serializable to elements in the backing class to enable serialization of encrypted property stores.
```c#
// Example of SerializerRedirect -- This adds [DataMember] to the encrypted backing field for the "Integer" property.
[SerializerRedirect(typeof (DataMemberAttribute))]
public virtual int Integer { get; set; }
```