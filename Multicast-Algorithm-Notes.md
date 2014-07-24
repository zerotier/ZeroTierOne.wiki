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

* Restriction prefix mask length (in bits)
* Maximum propagation depth per restriction prefix domain (hops)
* Bandwidth preload: balance to "preload" in bandwidth limit account (per device per multicast group, bytes)
* Bandwidth accrual: rate of accrual (per device per multicast group, bytes per second)
* Bandwidth max balance: maximum permitted balance (per device per multicast group, bytes)

All of these are virtual-network-wide parameters and are set globally by the netconf master for a given network.

Coders will find it helpful to take a look at:

* VERB_MULTICAST_FRAME and VERB_MULTICAST_LIKE in [Packet.hpp](https://github.com/zerotier/ZeroTierOne/blob/master/node/Packet.hpp)
* The handlers for these verbs in [PacketDecoder.cpp](https://github.com/zerotier/ZeroTierOne/blob/master/node/PacketDecoder.cpp)
* [MulticastGroup.hpp](https://github.com/zerotier/ZeroTierOne/blob/master/node/MulticastGroup.hpp)
* [BandwidthAccount.hpp](https://github.com/zerotier/ZeroTierOne/blob/master/node/BandwidthAccount.hpp)

The code is reasonably well commented, especially the verb definitions in Packet.hpp.

Peer-to-peer multicast is fundamentally a graph exploration problem. If you don't recall or haven't studied CS formally, [here is a refresher on basic graph traversal algorithms](http://youtu.be/zLZhSSXAwxI). We are interested in breadth-first traversal, the second method presented in the video.

At the high level, P5 works by allowing devices to subscribe to multicast groups (Ethernet multicast addresses) by sending MULTICAST_LIKE to those devices with which they have a direct peer-to-peer link. 

When a device sends a multicast, it submits it to other devices with a header, a [bloom filter](https://en.wikipedia.org/wiki/Bloom_filter), a FIFO queue (for breadth-first traversal), and a cryptographic signature identifying its original sender.

When devices receive a multicast, it validates it and then adds all the devices *it* knows about that are interested in its channel to the FIFO (until the FIFO is full). Then it sends the multicast along to the next peer in the queue. Bloom filter bits are also set and checked to avoid duplication, and a nonce (random value) is used to perturb the filter so that filter collisions will be random. Depth is incremented as well, and propagation terminated if the maximum depth is exceeded.

### Partitioning and the Restriction Prefix

Multicast propagation is linear from peer to peer, but the initial sender may submit a multicast packet more than once. Each submission will take a path restricted to those devices whose 40-bit (10 hex digit) ZeroTier addresses end with a given bit pattern. The length of this bit pattern is the length of the *propagation restriction prefix*. The number of times a multicast packet is submitted by its originating node is always equal to 2^N where N is the prefix length.

Let's say we set the prefix length to one. The originating peer that sends a multicast will send it twice, once with a prefix of 0 and once with a prefix of 1. This defines two paths through the peer to peer network. One path visits only devices with ZeroTier addresses whose last (least significant) bit is 0, and the other visits those whose last address bit is 1.

This allows a trade-off to be made between outbound bandwidth at the sender and multicast speed and reliability. The more bits are included in the restriction prefix, the more initial copies are sent and the shorter the path will be that each multicast takes. This results in fewer hops, lower latency, and less opportunity for packet loss.

It also exponentially increases the number of recipients a multicast can have. With a prefix length of 0 and a maximum propagation depth of 10, a maximum of 10 devices will get a multicast. With prefix length 1 this becomes 20, and with 2 it becomes 40. A prefix length of 8 and a maximum propagation depth of 10 would yield a network with a maximum of 2,560 recipients per multicast channel.

### Breadth-first Propagation

A peer to peer network is a graph; a bunch of devices connected together by links. To multicast over a peer to peer network, we have to traverse the graph and "visit" all the devices that are interested in it (or as many as possible). We have to do this efficiently, and in a way that protects against both intentional amplification attacks and unintentional pathological behavior.

ZeroTier's multicast propagation is breadth-first. Each multicast packet contains a FIFO of ZeroTier addresses. This is a list of next hops. Each receiving peer sends it to the top-most next peer on the queue and adds those devices it knows about to the end.

### The Role of Supernodes

If a peer, whether original sender or relay, tries to pass along a multicast and finds the FIFO empty, it sends it to a supernode. Supernodes only receive multicasts in this case.

Ordinary peers will not relay duplicate multicasts. They keep a history of those they've recently seen, and drop any that are redundant. Supernodes on the other hand will relay multicasts up to the maximum propagation depth. They will also accept multicasts even if their addresses don't match the restriction prefix domain, though they will respect the domain mask when passing them on.

The role of supernodes in multicast is to span sparsely connected groups of multicast recipients. Supernodes know about all devices and receive all MULTICAST_LIKE messages. As such, they can re-fill a multicast packet's FIFO if it becomes empty and keep propagation going.

In the future this role could be replaced by a DHT (distributed hash table) or some other mechanism for tracking multicast subscriptions globally.

### Bandwidth Quotas


### Prioritized Triage


### Additional Distinguishing Information (ADI)

## Multicast Bandwidth Quotas

## The Supernode Role in Multicast