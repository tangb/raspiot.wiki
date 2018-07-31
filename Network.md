This module helps you to configure device network.

The configuration page shows all networks available on wired and wireless network interfaces.

# Wired interface
Click on wired interface line to display current informations or click on `Configure` button to open configuration dialog.
On this dialog you'll be able to configure automatic ip address attribution (using your home DHCP server) or fixed ip address (manual).

# Wifi interfaces
You can find list of wireless networks on range of your device.
Click on wireless line of a network to display the connection informations.
You can easily connect to favorite network clicking on `Connect` button and specifying password.
Once connected to a network, the connect button is replace by a `Configure` button. This new button opens a dialog and offers you to:
* Change connection password
* Enable/disable network: it allows to keep configuration but avoid to connect to this network
* Reconfigure network: it force interface reconfiguration. Use it in case of trouble.
* Forget network: clear all configuration for this network on this interface.

## Multiple networks
A wifi interface can store multiple networks credentials. Just connect once to it and the device will automatically connect to available one.

## Hidden network
You can connect to hidden network specifying all network info using `Connect to hidden network` button.

# Multiple wifi dongles
RaspIot supports multiple wifi dongles.
It configures separately all interfaces and networks. It means you need to specify twice the network password in case you want to connect with 2 dongles on the same network.

To enable new interface on RaspIot:
* plug your dongle on a free USB port
* click on `Scan wifi networks` button
* new interface should appear