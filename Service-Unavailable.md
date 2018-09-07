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
   rm /home/torquebox/oadr/log/*
   ```
1. exit back to the nebland user
   ```
   exit
   ```
1. restart torquebox
   ```
   sudo start torquebox
   ```
After deleting the log files, you can alternatively restart the VM image.