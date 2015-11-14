### Keyrings
As a way to shortcut development for 3rd party users, a keyring management system has been provided to import and export keys. This can be achieved with the Import(), ImportFromStream() and ExportToStream() commands in the Keyring object. You can do partial exports on keyrings if so desired by specifying either the key names or the keys themselves. You can also import a keyring into another keyring, which will add any keys that are not already loaded into the keyring object.

*Keyrings, when exported, contain encryption keys without any protection. Developers should take this into account when storing keys.*

A keyring may only have one of each key name loaded at a time. Keyrings can be assigned to instances, types, or globally. The keyring will be prioritized Global -> Type -> Instance when being evaluated for a given key. The global keyring is a static object available at **Keyring.GlobalKeyring**.

### EncryptionKey
All cryptographic wrappers inherit from EncryptionKey. If a developer wants to write their own cryptographic routines, it is necessary to extend this class.

The Key property is passed to the Encrypt and Decrypt method from the underlying library on demand; it is stored in protected memory and access to this secure information is managed by the library.

The State property is retained for when keys are being imported and exported, so any additional settings can be serialized and persisted by the developer of the cipher routine when managing keyrings.

It is advised that when developers create new key-based cryptography (instead of certificate-based), they provide a static "Create" method to generate cryptographically safe keys and initialization vectors.