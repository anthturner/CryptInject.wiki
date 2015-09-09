![CryptInject Logo](https://raw.githubusercontent.com/mzxgiant/CryptInject/master/cryptinject_header.png)
## Proxy-based Injectable Encryption Helper

CryptInject serves a simple purpose: help C# developers secure data within their software using robust modern encryption standards. 

Many developers rightfully view data security as a daunting task that's best left to "the experts." CryptInject, however, was designed with ease of use in mind. This helper binds to your existing data structure, enhancing it with extra fields to support in-memory encrypted data. 

CryptInject performs all the behind-the-scenes cryptographic magic as you access and change your properties. It helps you intercept functions to retrieve and change information in memory on an object associated with an encryptor, so that you don't have to expose the unencrypted data. You don't need to manage the encryption itself within your application, beyond creating its proxy.

If you require more advanced flexibility, you can slot in custom cryptographic and serialization functions. If you don't wish to add in custom functions, you can also select from an included palette of basic built-in routines.