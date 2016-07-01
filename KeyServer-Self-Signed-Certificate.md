## How to create a new self-signed certificate?

The HTTPs socket uses an external certificate file for SSL security. This certificate could be generated easyly using `keytool` (included on [[Oracle Java 8 (JRE)|JavaRE-Install]]) using a command like this:

```cmd
keytool -genkey -alias KeyServer -keypass 123456 -keystore HTTPS_keystore.ks -storepass 123456 -validity 720
```

**Note:** Customize it with your own requierements. [[+Info](http://docs.oracle.com/javase/8/docs/technotes/tools/windows/keytool.html)]