Tips and guides for Windows users:

## Changing a virtual network from "public" to "private" or "work network."

By default, virtual networks are considered "public networks" by Windows. If you have Windows firewall enabled, this means that incoming connections to your computer are heavily restricted. Most local services on your computer will not be accessible on the virtual LAN.

If you're joining public networks, this is likely what you want. But if you're using a private network, you might want to make Windows consider it a "private" or "work" network and apply a lower security standard to it, allowing incoming connections for things like file sharing.

The usual method of changing this is to go to Control Panel -> Network and Sharing Center:

![](https://www.zerotier.com/img/blog/winNetworkAndSharingCenter.png)

