## Introduction

The following page shows the structure used by KeyServer for custom its settings. You can use it as template.

## Configuration  file structure (Template)

```properties
# Copyright 2016.
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
#      http://www.apache.org/licenses/LICENSE-2.0
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# limitations under the License.

## General Settings
ksCheckUpdates=3600000

## HTTPS Server Configuration
serverAddress=0.0.0.0
serverPort=1443

## SSL parameters
# Values for SSL Context: SSLv2, SSLv3, TLS, TLSv1, TLSv1.1, TLSv1.2
####serverSSLContext=TLSv1.2  # DEPRECATED
serverKeyStoreFile=ksserverkey.jks
serverKeyStorePassword=123456
serverKeyManagerPassword=123456
####serverBacklog=0  # DEPRECATED
# Values for serverKeyManagerFactory: PKIX, SunX509
####serverKeyManagerFactory=SunX509  # DEPRECATED
# Values for serverTrustManagerFactory:	PKIX (X509 or SunPKIX), SunX509
####serverTrustManagerFactory=SunX509  # DEPRECATED
# Values for serverKeyStore: jceks, jks, pkcs12
####serverKeyStore=JKS  # DEPRECATED
# Ciphers names separated with commas.
#### serverCiphersSuites=TLS_DHE_DSS_WITH_AES_128_GCM_SHA256, TLS_DHE_DSS_WITH_AES_128_CBC_SHA256, TLS_DHE_DSS_WITH_AES_128_CBC_SHA, SSL_DHE_DSS_WITH_3DES_EDE_CBC_SHA  # DEPRECATED

## Data Base Configuration
dbAddress=127.0.0.1
dbPort=6379
dbPassword=foobared
dbIndex=0
dbCheckInterval=1000

## IP White List file
whiteList=IP_whitelist.txt
```

## Config file parameters description

**General**
- *ksCheckUpdates*: This field is mandatory and the uints used are milliseconds. This value is used to set the interval value in milliseconds for check if there are a new KeyServer version available on GitHub. This interval is used to verify if the KeyServer HTTPS server certificate has been expired too. The value must be greather than 60000ms.

**HTTPS Server Configuration**
- *serverAddress*: IP listener address for KeyServer incoming requests.
- *serverPort*: KeyServer listening port.

**SSL parameters**
- ~~*serverSSLContext*:~~
- *serverKeyStoreFile*: Private key used to https:// KeyServer requests.
- *serverKeyStorePassword*: Key used to load the private key.
- ~~*serverBacklog*: This field is used to define the number of incoming parallel HTTPS connections that the KeyServer will be accept. The `0` value, means that the KeyServer accept the number of parallel conections specified by the operating system.~~
- *serverKeyManagerPassword*:
- ~~*serverTrustManagerFactory*:~~
- ~~*serverKeyStore*:~~
- ~~*serverCiphersSuites*: Cipher suites available for the KeyServer HTTPS connection.~~

**Data Base Configuration**
- *dbAddress*: Redis database server IP.
- *dbPort*: Redis database port.
- *dbPassword*:  This field is mandatory for security reasons. Be sure that this password is equals than the  specified during [Redis database security configuration process](Redis-Install).
- *dbIndex*: This field is optional. It's required when the private keys will be stored in a Redis DB index different to 0. If the specified value is not valid or not included on config file, KeyServer will show a warning message and the execution will continue normally using 0 as DB index.
- *dbCheckInterval*: This field is mandatory. Value specified in milliseconds. This value represents when the Redis DB connection will be tested with a PING periodically. If the DB connection is broken when the KeyServer is running, it will try to connect automatically. The field value must be greather than 100ms.

**IP White List**
- *whiteList*: List with the IP authorized to use this KeyServer. If this file is not pressent, all incomming IP  connections will be processed.

