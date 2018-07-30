This module helps you to configure device network.

The configuration page shows all networks available on all device network interfaces.
You will find the ethernet interface and all wifi interfaces.

# Ethernet interface
Click on ethernet line to display current informations or click on `Configure` button to open configuration dialog.
On these dialog you'll be able to configure automatic ip address attribution (using DHCP server on your network) or fixed ip address.

# Wifi interfaces
You can find list of wireless networks on range of your device.
You can easily connect to favorite one clicking on `Connect` button and specifying password.
Once connected to a network, the connect button is replace by a `Configure` button. This new button opens a dialog and offers you to:
* Change connection password
* Enable/disable network: it allows to keep configuration but avoid to connect to this network
* Reconfigure network: it force interface reconfiguration. Use it in case of trouble.
* Forget network: clear all configuration for this network on this interface.

# Multiple wifi dongles
RaspIot supports multiple wifi dongles.
It configures separately all interfaces and networks. It means you need to specify twice the network password in case you want to connect with 2 dongles on the same network.

To enable new interface on RaspIot:
* plug your dongle on a free USB port
* click on `Scan wifi networks` button
* new interface should appear