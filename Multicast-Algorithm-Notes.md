## Introduction

Ethernet multicast allows one device on an Ethernet network to send a message to many others that subscribe to a given multicast channel. Broadcast is the same thing except the message is sent to *all* devices over the broadcast (ff:ff:ff:ff:ff:ff) channel.

Implementing this efficiently in a virtualized setting is difficult. Scaling Ethernet networks (whether physical or virtual) to enormous sizes is also difficult, as broadcasts and multicasts quickly become bandwidth hogs if the number of recipients is large.

This article describes the algorithm currently in use by ZeroTier One to implement multicast over a peer to peer network overlay. It's a work in progress. Reading the code is also helpful. This write-up may not be absolutely complete, but the code works and so it hopefully is. :)

### Defining the Problem

It's important to define the problem in a nuanced way. Simply saying "all multicast should reach all recipients always" results in a problem that is impossible to solve, as bandwidth overhead would quickly approach infinity.

I began by defining the multicast problem in a way that I thought would capture the utility of multicast for the huge majority of users. You can't necessarily be all things to everyone, but in this case you can be most things to almost everyone.

On almost all Ethernet networks, multicast is used for two things: host discovery and service announcement. Host discovery is absolutely critical and must work, while service announcements are desired but not as critical. (Usually service relationships that are critical, such Windows domain servers, do not rely on multicast or only rely on it for initial discovery prior to endpoint registration.)

Some applications do want 100% reliable multicast, but those tend to also be the kinds of applications that want super-low latency and other things that aren't achievable over a WAN. We'll leave those for now. If ZeroTier is ever adapted to work in an intra-data-center SDN capacity, perhaps the multicast algorithm will be tweaked, or a second propagation algorithm with different performance trade-offs added for that use case.

As it stands now, these are the goals for multicast:

1. Ethernet multicast should be very reliable in areas that are critical to network operation, such as IPv4 ARP or IPv6 NDP (IP -> MAC lookups).

2. Best effort to deliver should always be made, but when there are too many recipients multicast service should degrade gracefully and in a utility-maximizing way. It should not just break. It should also be possible to tune these parameters.

3. The propagation algorithm should be robust against either intentional or unintentional flooding. It should be very hard to cheat bandwidth quotas.

## Partitioned Peer-to-Peer Breadth-first Propagation with Prioritized Triage (P5)

I call this algorithm P5 for short, which comes from counting the P's. The P5 algorithm has the following tunable parameters. Don't worry if they don't make sense yet. They'll be explained as we go.

* Restriction prefix length (bits)
* Maximum propagation TTL (hops) *(this is called depth in the source but that's a bit of a misnomer)*
* Bandwidth preload: starting balance in bandwidth limit accounts (per sender per multicast group, bytes)
* Bandwidth accrual: rate of accrual (per sender per multicast group, bytes per second)
* Bandwidth max balance: maximum permitted balance (per sender per multicast group, bytes)

All of these are virtual-network-wide parameters and are set globally by the netconf master for a given network. (Nothing would prevent them from being locally overridden.)

Coders will find it helpful to take a look at:

* VERB_MULTICAST_FRAME and VERB_MULTICAST_LIKE in [Packet.hpp](https://github.com/zerotier/ZeroTierOne/blob/master/node/Packet.hpp)
* The handlers for these verbs in [PacketDecoder.cpp](https://github.com/zerotier/ZeroTierOne/blob/master/node/PacketDecoder.cpp)
* [MulticastGroup.hpp](https://github.com/zerotier/ZeroTierOne/blob/master/node/MulticastGroup.hpp)
* [BandwidthAccount.hpp](https://github.com/zerotier/ZeroTierOne/blob/master/node/BandwidthAccount.hpp)

Peer-to-peer multicast is fundamentally a graph exploration problem. If you don't recall or haven't studied CS formally, [here is a refresher on basic graph traversal algorithms](http://youtu.be/zLZhSSXAwxI). We are interested in breadth-first traversal, the second method presented in the video.

### Overview

P5 works by allowing devices to subscribe to multicast groups (Ethernet multicast addresses) by sending MULTICAST_LIKE to those devices with which they have a direct peer-to-peer link. Multicasts then propagate linearly from peer to peer along lines defined by these subscriptions and in order of most recent unicast activity (priority triage).

When a device sends a multicast, it submits it to other devices with a header, an almost empty (except for itself) [bloom filter](https://en.wikipedia.org/wiki/Bloom_filter), a FIFO queue (for breadth-first traversal), and a cryptographic signature of the packet and all immutable header fields identifying it as the original sender.

When a device receives a multicast, it validates it and then adds all the devices *it* knows about that are interested in its group to the FIFO (until the FIFO is full). Then it sends the multicast along to the next peer in the queue. Bloom filter bits are also set and checked to avoid duplication, and a nonce (random value) is used to perturb the filter so that bloom filter collisions will be randomized across individual packet events.

### Partitioning and the Restriction Prefix

Multicast propagation is linear from peer to peer, but the initial sender may submit a multicast packet more than once. Each submission will take a path restricted to those devices whose 40-bit ZeroTier addresses end with a given bit pattern. The length of this bit pattern is the length of the *restriction prefix*. The number of times a multicast packet is submitted by its originating node is always equal to 2^N where N is the prefix length.

Let's say we set the prefix length to one. The originating peer that sends a multicast will send it twice, once with a prefix of 0 and once with a prefix of 1. This defines two paths through the peer to peer network. One path visits only devices with ZeroTier addresses whose last (least significant) bit is 0, and the other visits those whose last address bit is 1.

This allows a trade-off to be made between outbound bandwidth at the sender and multicast speed and reliability. The more bits are included in the restriction prefix, the more initial copies are sent and the shorter the path will be that each multicast takes. This results in fewer hops, lower latency, and less opportunity for packet loss.

TTL and prefix length together control the size of the multicast horizon, the maximum number of recipients per multicast. The size of the horizon is (2^PL * TTL) where PL is prefix length and TTL is the maximum number of hops. Increasing PL increases the horizon exponentially, while increasing TTL increases it linearly.

In terms of sender bandwidth, prefix length increases outbound bandwidth per sent multicast exponentially. A prefix length of 2 means each multicast must initially be sent 4 times, while 8 yields 256 copies from the initial submitter. TTL has no effect, as it controls propagation downstream.

Neither parameter has any effect on the bandwidth used by intermediaries along the way. The bulk of the burden always falls on a multicast's sender, as it should.

### Breadth-first Propagation

A peer to peer network is a graph; a bunch of devices connected together by links. To multicast over a peer to peer network, we have to traverse the graph and "visit" all the devices that are interested in it (or as many as possible). We have to do this efficiently, and in a way that protects against both intentional amplification attacks and unintentional pathological behavior.

ZeroTier's multicast propagation is breadth-first. Each multicast packet contains a FIFO of ZeroTier addresses. This is a list of next hops. Each receiving peer sends it to the top-most next peer on the queue and adds those devices it knows about to the end.

Breadth-first propagation is desirable as it means that a multicast will first visit all the devices that "surround" the original sender and will propagate from there radially. Chances are the people you want to see your service announcements the most are those with whom you and your friends / colleagues are communicating.

### The Role of Supernodes

If a peer, whether original sender or relay, tries to pass along a multicast and finds the FIFO empty, it sends it to a supernode. This is the only time supernodes typically get multicasts.

Ordinary peers will not relay duplicate multicasts. They keep a history of those they've recently seen, and drop any that are redundant. Supernodes on the other hand will relay multicasts up to their maximum TTL, even more than once. They will also accept multicasts even if their addresses don't match the restriction prefix mask, though they will respect it when passing them on.

The role of supernodes in multicast is to span sparsely connected groups of multicast recipients. Supernodes know about all devices and receive all MULTICAST_LIKE messages. As such, they can re-fill a multicast packet's FIFO if it becomes empty and keep propagation going.

In the future this role could be replaced by a DHT (distributed hash table) or some other mechanism for tracking multicast subscriptions globally. This may be more efficient if the user base grows dramatically. But as it stands the bandwidth cost on supernodes is small and the result is a simple and reliable system.

### Bandwidth Quotas

Each multicast group maintains a [BandwidthAccount](https://github.com/zerotier/ZeroTierOne/blob/master/node/BandwidthAccount.hpp) for each sender and each multicast group. This account begins with an initial balance and accrues additional balance up to a maximum. Each multicast packet sent by a given sender counts against this balance. Multicasts that would take the account into the red are dropped.

Since each multicast is cryptographically signed by its sender and since each relaying peer maintains its own account, floods are clipped globally. If a peer attempts to send too many multicasts, it will find itself isolated by its neighbors until nobody will propagate multicasts from it for that channel. But as time goes by, this will eventually lift as the account accrues a balance again.

Note that peers also will not propagate multicasts for which they have no interest, so attempts to "push" multicasts for made-up or uninteresting multicast groups will also fail.

### Propagation Priority and Prioritized Triage

If the size of the multicast horizon (theoretical maximum recipients) is less than the number of devices on a network interested in a given multicast group, multicast is about as reliable as a wired network (neglecting Internet packet loss). If that number increases to beyond the horizon, some recipients will no longer receive messages.

But which? Who gets triaged?

When a peer adds addresses to a multicast packet's FIFO, it adds them in order of which peers have most recently sent or received unicast frames. This means that multicast packets travel along lines defined by unicast packets.

In the original design notes I called this "implicit social ordering," meaning that the people most likely to get your multicasts in an oversubscribed group are those with whom you are interacting (and those with whom they are interacting, and so on).

The idea here is to degrade gracefully and in a utility-preserving manner. Chances are the people whose advertised services you're going to be most interested in reaching are going to be the ones with whom you're communicating regularly.

If this assumption proves false in the field, this sort order can be changed without impacting the protocol design.

### Additional Distinguishing Information (ADI)

If you look at [MulticastGroup](https://github.com/zerotier/ZeroTierOne/blob/master/node/MulticastGroup.hpp), note that there are two fields: MAC and ADI. ADI stands for *additional distinguishing information*.

ADI was added to our concept of multicast group to deal with badly designed (or ancient) protocols that are very important but that make use of either indiscriminate broadcast (ff:ff:ff:ff:ff:ff) or an oversubscribed multicast group. The big offender here is IPV4 ARP, which uses broadcast.

For these, special code can be added that recognizes packets of this type and examines them to extract additional information. ARP is currently the only packet type handled in this way. For ARP, ADI contains the 32-bit IP address in question. This transforms it from an indiscriminate broadcast protocol to a highly specific almost-unicast.

IPv6 NDP is much better behaved. It uses multicast groups comprised of 24 bits of the IPv6 address, meaning that more than one listener on each IPv6 address' multicast group is unlikely in networks with fewer than 16 million nodes.

## Potential Future Modifications

### IPv4 ARP and NDP emulation

To make IPv4 ARP and IPv6 NDP even more reliable, they could be handled out-of-band. There are various ways this could be done, but taking them off the normal multicast system would also improve security by making ARP/NDP spoofing and poisoning impossible.

### DHT and/or supernode-administered database to replace MULTICAST_LIKE

The system of peer-to-peer MULTICAST_LIKE announcement could be replaced by a centralized or DHT-based database of multicast groups and members. This would allow the supernodes to be cut out of the multicast propagation system entirely, since their role as bridge between sparsely connected groups would no longer be necessary.

### Exponential propagation

An option for exponential propagation could be added, such as by increasing the number of prefix bits stochastically and subdividing propagation paths. This would require that the prefix be moved from the immutable field section to the mutable section, which would likely be okay.

This combined with a tree building algorithm could result in a more efficient multicast system, especially for applications that want it to be both lower latency and more reliable.

### Common Chunk Caching

Many multicasts contain redundant sections, or are wholly redundant. Instead of sending each multicast whole, it could be divided up into chunks using a binary diff algorithm and chunks cached for some period of time. This could reduce bandwidth considerably for things like mDNS, Netbios, and other redundant broadcasts.
