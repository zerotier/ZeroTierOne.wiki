There are two parts to this FAQ. The first part gives you a less technical overview, while the second part dives into the specifics.

## Part 1: Common Questions

### What's the big picture?

All traffic is encrypted from source to destination using strong (256-bit) encryption and is authenticated via public key cryptography (256-bit elliptic curve). More details are below in the "more technical" section of this FAQ.

ZeroTier uses code from [NaCl](http://nacl.cr.yp.to), Daniel J. Bernstein's very highly regarded cryptographic library, as well as several algorithms of his design. The way these algorithms are used is identical to the way they're used in NaCl. (ZeroTier uses a version of the "crypto_box_curve25519xsalsa20poly1305" composition from NaCl.)

The ZeroTier code base itself has been very stable for over a year, but has not yet been professionally audited. Such an audit is planned for the future. It has been informally reviewed by colleagues of ours in computer security, and no significant problems in its overall design were found.

At present it does lack one security feature present in *some* other protocols: [forward secrecy](http://en.wikipedia.org/wiki/Forward_secrecy). This improvement is also planned for the future.

So to summarize: ZeroTier is secure, but we cannot guarantee that it is *perfectly* secure. Nobody can make such a guarantee; if you find someone claiming that any system is infallible or "uncrackable" you are dealing with [cryptography snake oil](https://www.schneier.com/crypto-gram-9902.html#snakeoil).

Like most security professionals **we recommend defense in depth**. Defense in depth means not trusting a single approach or system with all your security. Even if your services run over a secure virtual network (like ZeroTier or another), it's a good idea to *also* guard them with some form of secure authentication. If the data you're transmitting is extremely sensitive (like customer credit card numbers for example), it's a good idea to use a second encrypted channel like SFTP or SSL or to encrypt the data with GPG or a similar tool prior to transferring it between secure enclaves.

Defense in depth means that the compromise of one layer doesn't destroy your entire security posture. All competent security systems should be *hard* to compromise, and with defense in depth you get to benefit from multiple layers of such difficulty.

### Can you (meaning ZeroTier One LLC) read my traffic?

For direct unicast traffic, no. It may be relayed through our servers if you can't establish a peer to peer link, but all we can see is packets of encrypted gibberish. We don't have the keys.

Multicast traffic -- traffic destined for multiple recipients on a virtual network -- is passed from peer to peer and might be read by any member of a virtual network or by ZeroTier's supernodes. For multicast that's the point. This stuff is intended for distribution on a network. It's stuff like mDNS/Bonjour and Netbios announcements, IP location queries, and other plumbing-related traffic.

### What dangers am I exposing myself to by joining virtual networks?

It depends on the network and who else is allowed to join it. 

Private ZT1 networks could be compared to encrypted WiFi with "WPA2 enterprise" authentication and MAC whitelisting. Only devices allowed by the network's administrator are allowed to connect. Public networks are like virtual coffee shop WiFi networks. You shouldn't trust either completely, but you should trust public networks less. Anyone in the world can join them.

If you join public networks, we recommend that you take special care to make sure nothing is shared (without authentication) that you don't want others to see. Things to look for include directories that are shared with "guest" access (no user/password required), iTunes or other music player shares, iPhoto or other photo apps that might support LAN sharing, chat programs, and editors that support LAN collaboration. Make sure these sharing features are restricted or turned off unless you want people to freely access them. Don't secure things with easy passwords.

Wide-open shared directories that allow anyone to _write_ files are particularly hazardous since someone could deposit a malicious executable file there. Then you might run it without realizing where it came from.

Make sure your operating system is fully up to date and all security patches are applied. In most cases this can be accomplished by turning on automatic updates.

All that advice is more or less universal. If ZeroTier One public networks are like virtual coffee shops, then real coffee shops are like... real ones. You should not trust those networks either.

### Where is my private key stored?

Your private key is stored in a file called _identity.secret_, which is located in ZeroTier One's system-wide data directory. Where this is saved varies by operating system. Here are some common locations:

Macintosh: /Library/Application Support/ZeroTier/One/identity.secret<br>
Linux: /var/lib/zerotier-one/identity.secret<br>
Windows: C:\ProgramData\ZeroTier\One\identity.secret

This key defines your identity on the network, so be careful not to store it somewhere insecure. If someone steals it they can impersonate your computer on any virtual network you're a member of, as well as decrypt your traffic.

Since this key defines your identity, this also means you can move a ZeroTier One identity by moving it. Deleting identity.public and identity.secret on one machine and copying them from another makes the target system have the same address. (Right now you can't share an address between devices. Trying to do so will cause one to get packets for the other and things like TCP won't work.)

### You say duplicating ZeroTier addresses or impersonating nodes is extremely difficult. How difficult is it?

Very, but not absolutely impossible. Since it's not impossible, we do not recommend that you use a node's ZeroTier One address (or its virtual IP, etc.) _alone_ as a method of secure authentication. The good news is that there are many things that do their own much more secure authentication and you probably already use them: SSH, SFTP, TLS/SSL, and so on.

Using network addresses as lone security credentials for authentication is _always_ considered a bad idea no matter what kind of network you are on. It's actually a lot harder to impersonate an address on a ZeroTier One network than it is on a regular LAN or on the open Internet.

## Part 2: Even More Geeky Technical Stuff

### What algorithms does ZeroTier One use and how does it use them?

Cryptographic key exchange is performed using [Curve25519](http://cr.yp.to/ecdh.html), a 256-bit elliptic curve key agreement algorithm. Digital signatures use its relative, [ed25519](http://ed25519.cr.yp.to). Both of these were designed by [D. J. Bernstein](http://cr.yp.to/djb.html) and are well regarded within the crypto community, but are not NIST standardized. They were chosen due to their security, speed, and the simplicity and portability of their implementations.

Another of DJB's algorithms is used for actual data encryption: [Salsa20](http://en.wikipedia.org/wiki/Salsa20). ZeroTier One uses it in 12-round reduced-round mode, which is faster than a full 20 rounds and is [still considered very secure](http://en.wikipedia.org/wiki/Salsa20#Cryptanalysis) according to the current state of the art in cryptanalysis. The cipher is used in an authenticated mode with a proper [encrypt-then-MAC](http://tonyarcieri.com/all-the-crypto-code-youve-ever-written-is-probably-broken) construction. MAC is performed using [Poly1305](http://cr.yp.to/mac.html) minus AES. Instead of AES, the first 32 bytes of the Salsa20 key stream are used to generate a unique MAC key for each packet. This construction was borrowed from the [NaCl](http://nacl.cr.yp.to) cryptography library where it goes by the name of "crypto_secretbox_xsalsa20poly1305."

### Why not use the faster/newer ChaCha variant of Salsa20?

Classic Salsa20 has received more cryptanalysis, so I decided to use that. The performance difference is almost undetectable in my testing on modern chips (e.g. Intel Core i5), and symmetric encryption does not rank highly in profiling analysis for this app.

### Why not use AES?

AES is perfectly fine, but several features of Salsa20 made it better for this app. The most attractive feature is the trivial key setup time. AES requires an expensive computation to "unpack" a key, while for Salsa20 it's almost free. Keys are juggled a lot, so this improves performance and reduces memory use. The other major attractive feature is the simplicity and easy code portability of the implementation.

The odds of someone finding a flaw in the ZeroTier One protocol or code base itself are infinitely greater than the odds of someone finding a major flaw in Salsa20 that allows them to actually read Salsa20-encrypted traffic.

### Why not use _insert other more commonly used crypto or networking library here_?

I wanted to ruthlessly avoid outside library dependencies, since this makes it easier to port and package the code. There are some future plans that benefit from this, like embedded and mobile applications.

Crypto libraries are notoriously bad for having weird home-grown build systems, weird coding standards, and a whole lot of other not-invented-here syndrome that makes them brutally irritating to port even to Windows let alone to other more obscure things. I cannot for the life of me understand what's wrong with using standard build systems, stdint.h/inttypes.h, standard SSE compiler intrinsics, etc., but evidently cryptographers disagree.

### More detail on "how hard is it to duplicate a ZeroTier One address?"

A 40-bit address is derived from your public/private key pair. A person would need to generate an average of about 2^40/2 or 549,755,813,888 public/private key pairs to have a good chance of hitting another one that yielded the same address. To make this even harder, we use a computationally expensive and cryptographically strong algorithm to do this derivation, which makes it very computationally expensive to perform all those 549 billion trials. Then, once they've generated an identity whose address collides with yours, they'd have to convince our supernodes to accept it over the one we already have on file. Addresses are first-come-first-claim, so they'd have to break into our servers to do that.

### Does ZeroTier One implement [forward secrecy](http://en.wikipedia.org/wiki/Forward_secrecy) or other advanced techniques?

No, and it isn't likely to do so. Simplicity, performance, and lack of shared state rank higher on the list of design priorities than further strengthening encryption.

ZeroTier One's goal is network virtualization across both local and wide area networks. Strong authentication is required to achieve that since it's nearly impossible to design a solid peer to peer protocol without it, and once you have cryptographic authentication you might as well also encrypt traffic. But the goal is not to fully reproduce the feature set of SSH, TLS, IPSec, or other more specifically security-geared protocols.

Use of protocols like these as additional layers of security is recommended if that level of protection is desired.