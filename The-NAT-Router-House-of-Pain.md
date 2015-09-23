# The NAT Router House of Pain

This page is used to track workarounds and weird hacks that have been added to the ZeroTier code base to deal with broken, restrictive, or otherwise sketchy NATs, routers, firewalls, and other network hardware.

***

### Mystery NAT #1 -- ignores zero-byte UDP keepalives

Apparently some NATs ignore zero-byte UDP packet keepalives. The customer in question reported a NAT (unknown brand) at their apartment complex with a 60 second UDP timeout that ignored zero-byte keepalive packets.

Workaround: As for 2015-09-22 in pre1.0.6 dev we changed NAT keepalives to carry a randomized four-byte junk payload as a workaround for this.

### Ubiquiti Edge

Ubiquiti Networks Edge Router Lite (ERLite-3, firmware 1.6.0) appears to have at least one and possibly two bugs:

1. Attempting to do normal NAT-t (hole punching) on a port also used for uPnP mapping apparently causes the router to stop accepting traffic from the outside world at all, period, on any port or mapping.

2. I also suspect that mapping uPnP to multiple hosts behind the router on the same UDP port causes issues, though I have not been able to confirm this. #1 is definitely true.

Workaround: OneService now creates a second random UDP socket if UPnP/NAT-PMP port mapping is enabled and uses this socket for that purpose, leaving the regular port for normal non-mapped operation. Thus uPnP/NAT-PMP will not map to the same port as normal traffic.
