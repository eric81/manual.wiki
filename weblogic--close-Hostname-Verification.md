生成环境weblogic出现了ca ssl等相关的错误，如：
```
<Notice> <Security> <BEA-090898> <Ignoring the trusted CA certificate
 "CN=GlobalSign,O=GlobalSign,OU=GlobalSign Root CA - R3".
 The loading of the trusted certificate list raised a certificate parsing
 exception PKIX: Unsupported OID in the AlgorithmIdentifier
 object: 1.2.840.113549.1.1.11.> 
```

出现类似和CA相关的错误，可以关闭weblog证书校验去解决。

关闭办法：weblogic控制台，服务器配置中的SSL项， 主机名验证配置改为：“无”

![img](http://img1.ph.126.net/5PW6EgMAt3r1-nuHy7NqpA==/6631805538003723766.png)