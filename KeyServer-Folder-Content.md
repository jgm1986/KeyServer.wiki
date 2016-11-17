# Folder Content

A correct installation of the KeyServer tool should be contain the following files and directories:

```
/
|
├───logs/ 							# Logs folder.
|   |
|   ├───security/ 					# Security logs folder.
|   |   |
|   |   ├───security.log       		# Current security log.
|   |   |
|   |   └───archived.20xx-xx-xx.log	# Archeived security log.
|   |
|   └───status/						# KeyServer status logs folder.
|       |
|       ├───status.log       		# Current status log.
|       |
|       └───archived.20xx-xx-xx.log	# Archeived security log.
|
├───KeyServer-vx.x.x.jar			# KeyServer executable .jar file.
|   
├───general.properties				# KeyServer configuration file*.
|
└───HTTPS_keystore.ks				# HTTPs certificate file**.

```

**Notes**

\* The user can change the 'general.properties' file place and name if it's specified as input parameter during KeyServer launch command. *See: [[How to use? / Launch KeyServer instance. / Optional fields.|KeyServer-Launch-Optional]]*

\*\*The HTTPs server certificate name and location can be specified on 'general.properties' configuration file.