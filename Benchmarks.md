|Type  	|AES   	|3DES  	|AES-3DES	|None|
|---	|:-:	|:-:	|:-:	|:-:	|
|Guid	|2s   	|9s   	|11s   	|2ms   	|
|Int32	|1s   	|8s   	|10s   	|1ms   	|
|String	|1s   	|8s   	|9s   	|1ms   	|
Above numbers are based on executing 100,000 retrievals of the given type.

|Type  	|Without CryptInject   	|With CryptInject   	|
|---	|:-:	|:-:	|:-:	|
|BinaryFormatter Serialize 10000x   	|0.200s   	|1s   	|
|BinaryFormatter Deserialize 10000x   	|0.220s   	|0.757s   	|
|DataContract Serialize 10000x   	|0.202s   	|0.331s   	|
|DataContract Deserialize 10000x   	|0.099s   	|0.204s   	|
|JSON.NET Serialize 10000x   	|0.038s   	|0.308s   	|
|JSON.NET Deserialize 10000x   	|0.100s   	|0.263s   	|
All numbers are relative to running the operation 10,000 times.

EF and NHibernate metrics will be added shortly.

All benchmarks are made available via CryptInject.Tests in the "Performance" category.