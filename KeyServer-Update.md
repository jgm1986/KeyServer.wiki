# KeyServer Update

## Manual Process

Please follow these steps for update your KeyServer instance to the last version.

 1. If you have a KeyServer running on your server, please stop it before continue.
 2. Go to the KeyServer project repository: [https://github.com/mami-project/KeyServer](https://github.com/mami-project/KeyServer)
 3. Go to '[https://github.com/mami-project/KeyServer/releases](https://github.com/mami-project/KeyServer/releases "releases")' section.
 4. Download the [last](https://github.com/mami-project/KeyServer/releases/latest "last") KeyServer .jar version.
 5. Remove the old KeyServer .jar file from your server.
 6. Execute the downloaded .jar file following [[this steps|KeyServer-Launch]].

 
## Using Script (Only for Linux OS)
 
  1. Close KeyServer if it's running.
  2. Execute the update script included inside *tools* directory: `tools/updates/update.sh`
  3. Launch the new KeyServer jar file as usual.