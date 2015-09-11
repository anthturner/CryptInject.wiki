|Type  	|AES   	|3DES  	|AES-3DES	|None|
|---	|:-:	|:-:	|:-:	|:-:	|
|Guid	|3.475s   	|11.257s   	|12.892s   	|0.027s   	|
|Int32	|2.799s   	|10.399s   	|12.398s   	|0.022s   	|
|String	|2.530s   	|9.988s   	|11.542s   	|0.025s   	|
Above numbers are based on executing 100,000 retrievals of the given type.

|Type  	|Without CryptInject   	|With CryptInject   	|
|---	|:-:	|:-:	|:-:	|
|BinaryFormatter Serialize 1x   	|0.0000394s   	|0.0002084s   	|
|BinaryFormatter Serialize 10000x   	|0.204s   	|1.256s   	|
|BinaryFormatter Deserialize 1x  	|0.0000876s   	|0.0178432s   	|
|BinaryFormatter Deserialize 10000x   	|0.693s   	|4.697s   	|
|DataContract Serialize 1x   	|0.0000253s   	|0.0002828s   	|
|DataContract Serialize 10000x   	|0.439s   	|0.484s   	|
|DataContract Deserialize 1x   	|0.0062295s   	|0.0040628s   	|
|DataContract Deserialize 10000x   	|0.439s   	|0.484s   	|
|JSON.NET Serialize 1x   	|0.0000135s   	|0.000109s   	|
|JSON.NET Serialize 10000x   	|0.049s   	|0.884s   	|
|JSON.NET Deserialize 1x   	|0.002128s   	|0.0408896s   	|
|JSON.NET Deserialize 10000x   	|0.492s   	|2.326s   	|

EF and NHibernate metrics will be added shortly.

All benchmarks are made available via CryptInject.Tests in the "Performance" category.