Tips and guides for Windows users:

## Changing a virtual network from "public" to "private" or "work network."

*Note: some versions of Windows may lack the group policy editor. We're working on instructions for these.*

By default, virtual networks are considered "public networks" by Windows. If you have Windows firewall enabled, this means that incoming connections to your computer are heavily restricted. Most local services on your computer will not be accessible on the virtual LAN.

If you're joining public networks, this is likely what you want. But if you're using a private network, you might want to make Windows consider it a "private" or "work" network and apply a lower security standard to it, allowing incoming connections for things like file sharing.

The usual method of changing this is to go to Control Panel -> Network and Sharing Center:

![](https://www.zerotier.com/img/blog/winNetworkAndSharingCenter.png)

Unfortunately there is an issue -- it's documented as GitHub issue #48 -- that makes it impossible to change the network's status there. Note that the virtual LAN says "Unidentified network" and the link below to change it is not a link.

Work is in progress to fix this, but in the short term there is a workaround. Go to the Start menu and type "gpedit.msc" to bring up the local group policy editor. Select Computer Configuration -> Windows Settings -> Security Settings -> Windows Firewall with Advanced Security -> Network List Manager Policies.

![](https://www.zerotier.com/img/blog/winLocalGroupPolicyEditor.png)

Then, on the right, double click on "Unidentified Networks". Under "Location Type" you can change the network location for these. Select "Private" to make them trusted private networks.

Note that this will apply to *all* virtual networks and other unidentified networks, not just one of them. You'll have to wait for issue #48 to be closed for the ability to individually configure them. :(
