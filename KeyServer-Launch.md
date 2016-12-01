# Launch KeyServer

Follow these steps for execute the KeyServer:

 1. Be sure that [[Redis database|Redis-Install]] is running and accessible by the KeyServer.
 2. Check if the [[KeyServer configuration file|KeyServer-Config-File]] contains your custom parameters.
 3. If will be necessary, please add the IP address from your authorized hosts to the [[Whitelist file|KeyServer-IPWhite-List]].
 4. The KeyServer instance runs under [[Java 8|JavaRE-Install]]. Please execute this command as 'root':
 ```
 $ sudo java -jar KeyServer-v0.3.3.jar

 ```
 5.  If all works correctly, the KeyServer will start and you'll see an output similar to:
     ```
[ INFO ] - Loading KeyServer parameters...


+------------------------------------------------------------------------+
|                          OpenSource KeyServer                          |
|                          --------------------                          |
+------------------------------------------------------------------------+
                                                                   v0.4.0
[ INFO ] - Configuration file correctly loaded.
[ INFO ] - Connecting to database.
[ INFO ] - Database connection established.
[ INFO ] - Loading HTTPs server certificate.
[ INFO ] - HTTPs server certificate correctly loaded.
[ INFO ] - Starting HTTP server...
[ INFO ] - Logging initialized @1454ms
[ INFO ] - jetty-9.3.z-SNAPSHOT
[ INFO ] - x509=X509@7f9f7fe4(keyserver.domain.com,h=[],w=[]) for SslContextFactory@3f8ba041(file:///home/tid/config/ksserverkey.jks,null)
[ INFO ] - Started ServerConnector@559ce2d{SSL,[ssl, http/1.1]}{0.0.0.0:1443}
[ INFO ] - Started @2247ms
[ INFO ] - KeyServer now is ready...
>>
     ```

**Note:**
You can launch an instance of this OpenSource KeyServer using an external configuration file with the [[optional input|KeyServer-Launch-Optional]].
