Type                        | Without CryptInject | With CryptInject | % Change
----------------------------|---------------------|------------------|--------
In-Memory Access (String)   | ~0.0001080s         | ~0.0001100s      | +1.9%
In-Memory Access (Int32)    | ~0.0001000s         | ~0.0001030s      | +3%
Binary Formatter Serialize  | 0.0000680s          | 0.0003208s       | +371.8%
Binary Formatter Deserialize| 0.0002004s          | 0.0093496s       | +4565.5%
Data Contract Serialize     | 0.0000275s          | 0.0000448s       | +62.9%
Data Contract Deserialize   | 0.0040989s          | 0.0043501s       | +6.1%
JSON.NET Serialize          | 0.0000226s          | 0.0000615s       | +172.1%
JSON.NET Deserialize        | 0.0018010s          | 0.0697849s       | +3774.8%

In-memory access benchmarks are approximated due to the potential for JIT optimization and should not be relied upon for hard and fast metrics. EF and NHibernate metrics will be added shortly.

All benchmarks are based on the same object, involving an AES key, a 3DES key, and an AES-3DES nested key.

All benchmarks are made available via CryptInject.Tests in the "Performance" category.