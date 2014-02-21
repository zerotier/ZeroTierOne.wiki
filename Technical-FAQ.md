## Network protocol

### Is this a meshnet?

Not quite. The protocol is symmetric (clients and "servers" are the same) and is designed from the ground up to evolve toward increasing levels of decentralization. The present deployment represents a compromise between the desire to decentralize and other concerns such as speed, robustness, and instant-on/zero-configuration capability.

Right now most communication is peer to peer but clients rely on supernodes to find one another and establish direct links. Supernodes can also relay traffic if a direct peer to peer link cannot be established. The list of global supernodes can be found in [Defaults.cpp](https://github.com/zerotier/ZeroTierOne/blob/master/node/Defaults.cpp).

### What's a supernode? What software do they run?

A supernode is just a regular node that sits on a server with a static globally reachable IP address and a lot of bandwidth. They run exactly the same software as a regular client. There are no closed-source extensions.

There are some slight differences in how they behave. If a client detects that its address is on the list of supernodes defined in _Defaults.cpp_, it behaves as a supernode. There are only two big differences: (1) supernodes do not actively ping other nodes except each other, and (2) supernodes will always keep propagating multicast frames even if they've seen them before.
