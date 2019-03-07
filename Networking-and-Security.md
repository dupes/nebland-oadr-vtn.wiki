### Default Network Settings
The default network configured on the appliance is a **NAT** network. Without getting into networking details, this type of network allows the appliance to connect to the outside while protecting the appliance from incoming connections.

In order to access SSH and the application running on the virtual machine, port forwarding is used.  Connections to port 2222 on the _localhost_ are forwarded to port 22 to the appliance (for SSH) and port 8181 on the _localhost_ are forwarded to port 80 (for the application).  If these default ports don't work for your environment, you can [modify the ports](Modify Port Forward).(modify the ports)[Modify Port Forward]


### SSH Access
The SSH credentials are:
* **user**: nebland
* **password**: ier5eiZ6ahkaiso

Using the default port forwarding scheme, the following command will connect to ssh from a Linux or Mac machine:

```
  ssh -p 2222 nebland@localhost
```

From a windows host, _putty_ can be used to connect over ssh.

### Change to Bridged Adapter
You should leave the default network settings as is unless you need to access the application outside of localhost or you need to share the VTN with others.

To directly access the ports on the appliance and/or share the appliance outside _localhost_, configure the appliance to use the _Bridged Adapter_.  Changing to this setting has security implications so be sure you know what you're doing before making the change.

The _Bridged Adapter_ setting will give the appliance an IP Address on the same network as the host machine.  After changing the network setting, either reboot the appliance or restart networking from the command line.