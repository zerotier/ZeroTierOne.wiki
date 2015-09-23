# The NAT Router House of Pain

This page is used to track workarounds and weird hacks that have been added to the ZeroTier code base to deal with broken, restrictive, or otherwise sketchy NATs, routers, firewalls, and other network hardware.

***

### Crappy apartment NAT ignores zero-byte keepalives

Apparently some NATs ignore zero-byte UDP packet keepalives. The customer in question reported a NAT (unknown brand) at their apartment complex with a 60 second UDP timeout that ignored zero-byte keepalive packets, causing TCP failover and route flapping.

**2015-09-22 1.0.6-dev**: Changed NAT keepalives to carry a randomized four-byte junk payload as a workaround for this. Also fixed a timing bug that caused them to go out a bit less frequently than intended.

### Ubiquiti Edge uPnP port conflict bug

Ubiquiti Networks Edge Router Lite (ERLite-3, firmware 1.6.0) appears to have at least one and possibly two bugs:

1. Attempting to do normal NAT-t (hole punching) on a port also used for uPnP mapping apparently causes the router to stop accepting traffic from the outside world at all, period, on any port or mapping.

2. I also suspect that mapping uPnP to multiple hosts behind the router on the same UDP port causes issues, though I have not been able to confirm this. #1 is definitely true.

**2015-09-23 1.0.6-dev**: OneService now creates a second random UDP socket if UPnP/NAT-PMP port mapping is enabled and uses this socket for that purpose, leaving the regular port for normal non-mapped operation. Thus uPnP/NAT-PMP will not map to the same port as normal traffic.
