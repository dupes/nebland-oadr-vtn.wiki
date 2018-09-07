   So you changed your password and don't remember what it is?  The following instructions walk you through resetting passwords using the rails console.

1. ssh to the VM (https://github.com/dupes/nebland-oadr-vtn/wiki/Networking-and-Security)
1. stop torquebox: 
   ```
   sudo stop torquebox
   ```
1. switch to the torquebox user:
   ```
   sudo su torquebox
   ```
1. cd to the oadr directory: 
   ```
   cd /home/torquebox/oadr
   ```

1. run the rails console: 
   ```
   rails console
   ```
It will take a minute or more for the console to start.  When the console is loaded, you'll get a jruby prompt.

1. query for the account that you want to change.  Here's how to query the admin account:
   ```
   account = Account.find_by_name('admin')
   ``` 
1. Run the following commands to change the password:
   ```
   account.password = "newpassword"
   account.password_confirmation = "newpassword"
   account.save
   ```
1. Exit from the console and exit to the original logged in user:
   ```
   exit
   exit
   ```
1. Restart torquebox:
   ```
   sudo start torquebox
   ```