### Start the appliance

After importing the appliance, the virtual machine can be started by selecting it in _Oracle VM VirtualBox Manager_ window and clicking the _green_ **start button**.

![](https://github.com/dupes/nebland-oadr-vtn/blob/gh-pages/images/start.jpg)  

Clicking start will open a virtual machine window and execute the virtual machine.  Once the machine is done booting, you will see the Ubuntu login screen in the virtual machine window.  

![](https://github.com/dupes/nebland-oadr-vtn/blob/gh-pages/images/running.jpg)  

The virtual machine forwards two ports from the virtual machine host and guest:
* Port 2222 (host) <-> 22 (guest)
* Port 8181 (host) <-> 80 (guest)

If your machine has services listening on these ports, the ports won't properly forward you'll need to [modify the ports](Modify Port Forward).

### Access the VTN application
Once the virtual machine has finished booting, the application will be available at http://localhost:8181.  It will take a few minutes before the VTN application is available.  If you see a **Service Unavailable** error message, wait a few minutes and then try again.  

![](https://github.com/dupes/nebland-oadr-vtn/blob/gh-pages/images/serviceunavailable.jpg)  
_Wait a few minutes and try again if you see the Service Unavailable message.  The application takes a few minutes to initialize._

Once the application is ready, you'll see the login screen.
![](https://github.com/dupes/nebland-oadr-vtn/blob/gh-pages/images/login.jpg)  
Login in with:
* **user:** admin
* **password:** testing

[[ :arrow_backward: Import the Appliance|Import the Appliance]] | [[ Networking and security :arrow_forward: |Networking and Security]]
