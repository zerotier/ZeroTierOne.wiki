(This is a work in progress...)

## Network protocol

### What protocol does this use?

The ZeroTier One protocol, an entirely new one. It does not use the OpenVPN protocol or any other existing VPN protocol.

### Is this a meshnet?

Not quite. The present deployment represents a compromise between the desire to decentralize and other concerns such as speed, robustness, instant-on/zero-configuration capability, and shipping something that works reliably _now_.

The protocol is peer to peer but clients rely on supernodes to find one another and establish direct links. Supernodes can also relay traffic if a direct peer to peer link cannot be established. The list of global supernodes can be found in [Defaults.cpp](https://github.com/zerotier/ZeroTierOne/blob/master/node/Defaults.cpp).

Supernodes also act as a trusted authority for identity lookup. Technically we could get by without this, but it would allow a very sophisticated attacker with a lot of processing power to poison the network or steal addresses. There are other ways to eliminate this potential but they are more complex.

The protocol is however designed to facilitate evolution toward a full meshnet if we want to take it there. The functionality of supernodes could in theory be replaced with a DHT and peer-to-peer NAT traversal without significant protocol changes to existing message types. Everything was designed to make reliance on supernodes as minimal as possible and to make supernodes as much like regular nodes as possible.

### What's a supernode? What software do they run?

A supernode is just an always-on regular node that sits on a server with a static globally reachable IP address and a lot of bandwidth. They run _exactly_ the same software as a regular client. There are no closed-source extensions.

There are some slight differences in how they behave. If a client detects that its address is on the list of supernodes defined in _Defaults.cpp_, it behaves as a supernode. There are only two big differences: (1) supernodes do not actively ping other nodes except each other, and (2) supernodes will always keep propagating multicast frames even if they've seen them before.

### Where is the protocol documented?

Right now you'll have to read the code. Start with [Packet.hpp](https://github.com/zerotier/ZeroTierOne/blob/master/node/Packet.hpp). An RFC is planned for the future once this is out of beta and the protocol is considered completely stable.

## Security and Cryptography

See [the security FAQ](ZeroTier-One-Security-FAQ).