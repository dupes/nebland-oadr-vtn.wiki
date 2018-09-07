1. ssh to the VM (https://github.com/dupes/nebland-oadr-vtn/wiki/Networking-and-Security)
1. stop torquebox: 
   ```
   sudo stop torquebox
   ```
1. switch to the torquebox user:
   ```
   sudo su torquebox
   ```
1. Delete the application log files
   ```
   rm /home/toruqebox/oadr/log/*
   ```
1. restart the VM image
