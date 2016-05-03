# KeyServer Launch: Optional Input Fields.

By default, the KeyServer try to load a properties file witch name 'general.properties' at the same place of the KeyServer .jar file.

You can specific another configuration file in different place and with other name using this command:

```
$ sudo java -jar KeyServer-v0.3.0.jar -c /home/USER/otherDir/ext_ks_conf.properties

```