The virtual machine forwards the following ports:
* Port 2222 (host) <-> 22 (guest)
* Port 8181 (host) <-> 80 (guest)

If your machine has services listening on these ports, you'll need to change the host port.  Here are instructions:

1. In the virtual machine window, select the **Machine -> Settings**  
![](https://github.com/dupes/nebland-oadr-vtn/blob/gh-pages/images/settings.jpg)  

2.  Select **Network** in the list on the left and click the **Port Forwarding** button
![](https://github.com/dupes/nebland-oadr-vtn/blob/gh-pages/images/portforward1.jpg).

3.  Selecting the **Port Forwarding** button opens the **Port Forwarding Rules** screen.  Update the ports as required and click **OK**.  After editing the rules, click OK on the **Port Forwarding Rules** screen and the **Settings** screen.  The changes will take affect immediately.
![](https://github.com/dupes/nebland-oadr-vtn/blob/gh-pages/images/pfrules.jpg).  