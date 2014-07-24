## Introduction

Ethernet multicast allows one device on an Ethernet network to send a message to many others that subscribe to a given multicast channel. Broadcast is the same thing except the message is sent to *all* devices over the broadcast (ff:ff:ff:ff:ff:ff) channel.

Implementing this efficiently in a virtualized setting is difficult. Scaling Ethernet networks (whether physical or virtual) to enormous sizes is also difficult, as broadcasts and multicasts quickly become bandwidth hogs if the number of recipients is large.

This article describes the algorithm currently in use by ZeroTier One to implement multicast over a peer to peer network overlay.

### Definition of the Problem

It's important to define the problem in a nuanced way. Simply saying "all multicast should reach all recipients always" results in a problem that is impossible to solve, as bandwidth overhead would quickly approach infinity.

I began by defining the multicast problem in a way that I thought would capture the utility of multicast for the huge majority of users. You can't necessarily be all things to everyone, but in this case you can be most things to almost everyone.

On almost all Ethernet networks, multicast is used for two things: host discovery and service announcement. Host discovery is absolutely critical and must work, while service announcements are desired but not as critical. (Usually service relationships that are critical, such Windows domain servers, do not rely on multicast or only rely on it for initial discovery prior to endpoint registration.)

Some applications do want 100% reliable multicast, but those tend to also be the kinds of applications that want super-low latency and other things that aren't achievable over a WAN. We'll leave those for now. If ZeroTier is ever adapted to work in an intra-data-center SDN capacity, perhaps the multicast algorithm will be tweaked, or a second propagation algorithm with different performance trade-offs added for that use case.

As it stands now, these are the goals for multicast:

1. Ethernet multicast should be very reliable in areas that are critical to network operation, such as IPv4 ARP or IPv6 NDP (IP -> MAC lookups).

2. Best effort to deliver should always be made, but when there are too many recipients multicast service should degrade gracefully and in a utility-maximizing way. It should not just break. It should also be possible to tune these parameters.

3. The propagation algorithm should be robust against either intentional or unintentional flooding.

4. Mobile devices and other bandwidth-constrained things should be able to opt out of all but critical messages.

## Partitioned Peer-to-Peer Breadth-first Propagation with Prioritized Triage (P5)

I call this algorithm P5 for short, which comes from counting the P's. The P5 algorithm has the following tunable parameters. Don't worry if they don't make sense yet. They will.

* Restriction prefix length (in bits)
* Maximum propagation depth per restriction prefix domain (hops)
* Bandwidth preload: balance to "preload" in bandwidth limit account (per device per multicast channel, bytes)
* Bandwidth accrual: rate of accrual (per device per multicast channel, bytes per second)
* Bandwidth max balance: maximum permitted balance (per device per multicast channel, bytes)

Coders will find it helpful to take a look at:

* VERB_MULTICAST_FRAME and VERB_MULTICAST_LIKE in Packet.hpp
* The handlers for these verbs in PacketDecoder.cpp
* MulticastGroup.hpp
* BandwidthAccount.hpp

The code is reasonably well commented, especially the verb definitions in Packet.hpp.

### Partitioned



### Peer-toPeer Breadth-first Propagation

A peer to peer network is a graph; a bunch of devices connected together by links. To multicast over a peer to peer network, we have to traverse the graph and "visit" all the devices that are interested in it (or as many as possible). We have to do this efficiently, and in a way that protects against both intentional amplification attacks and unintentional pathological behavior.

For those who don't recall, [here is a refresher on graph traversal algorithms](http://youtu.be/zLZhSSXAwxI). We are interested in breadth-first traversal, the second method presented in the video.

### Additional Distinguishing Information (ADI)

## Multicast Bandwidth Quotas

## The Supernode Role in Multicast
