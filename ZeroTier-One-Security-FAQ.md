### How secure is this thing?

Unicast traffic -- traffic from one computer directly to another -- is encrypted using 256-bit encryption end to end. Multicast traffic such as service broadcasts is also encrypted but is forwarded along to many nodes, which of course is the intent of multicast to begin with.

The algorithms used by ZeroTier One are themselves very strong and have been the subject of quite a bit of professional cryptanalysis, but ZeroTier One itself is a new network protocol implemented by a new code base. It hasn't been subjected to the same level of scrutiny (yet). Most cryptosystems are broken not by direct attacks against ciphers but by indirect attacks against implementations, so you should not trust ZeroTier One _absolutely_.

It all boils down to how paranoid you are. ZeroTier One's encryption and authentication gives you one layer of security. If you are really concerned, add more. (In security this is called defense in depth.) There are many encrypting protocols available that have been more thoroughly studied: SSH, SSL/TLS, etc. Use those.

### Can you read the traffic I send over the network?

No, since we don't have your private key. It may sometimes be relayed through our servers (only before a P2P link is made or if one cannot be established) but all we can see is _that_ you are communicating and a little bit of information like packet sizes. Packet content just looks like encrypted gobbledegook to us or anyone else monitoring your connection.

### You say duplicating ZeroTier addresses or impersonating nodes is extremely difficult. How difficult is it?

Very, but not absolutely impossible. Since it's not impossible, we do not recommend that you use a node's ZeroTier One address (or its virtual IP, etc.) _alone_ as a method of secure authentication. The good news is that there are many things that do their own much more secure authentication and you probably already use them: SSH, SFTP, TLS/SSL, and so on.

Using network addresses as lone security credentials for authentication is _always_ considered a bad idea no matter what kind of network you are on. It's actually a lot harder to impersonate a node on a ZeroTier One network than it is on a regular LAN or on the open Internet.

For the geeks, here's the answer in more detail: A 40-bit address is derived from your public/private key pair. A person would need to generate an average of about 2^40/2 or 549,755,813,888 public/private key pairs to have a good chance of hitting another one that yielded the same address. To make this even harder, we use a computationally expensive and cryptographically strong algorithm to do this derivation, which makes it very computationally expensive to perform all those 549 billion trials. Then, once they've generated an identity whose address collides with yours, they'd have to convince our supernodes to accept it over the one we already have on file. Addresses are first-come-first-claim, so they'd have to break into our servers to do that.

## Part 2: Really Geeky Technical Stuff

### What algorithms does ZeroTier One use and how does it use them?

Cryptographic key exchange is performed using [Curve25519](http://cr.yp.to/ecdh.html), a 256-bit elliptic curve key agreement algorithm. Digital signatures use its relative, [ed25519](http://ed25519.cr.yp.to). Both of these were designed by [D. J. Bernstein](http://cr.yp.to/djb.html) and are well regarded within the crypto community, but are not NIST standardized. They were chosen due to their security, speed, and the simplicity and portability of their hardware implementations.

Another DJB algorithm is used for actual data encryption: [Salsa20](http://en.wikipedia.org/wiki/Salsa20). ZeroTier One uses it in 12-round reduced-round mode, which is faster than a full 20 rounds and is [still considered very secure](http://en.wikipedia.org/wiki/Salsa20#Cryptanalysis) according to the current state of the art in cryptanalysis. The cipher is used in an authenticated mode with a proper [encrypt-then-MAC](http://tonyarcieri.com/all-the-crypto-code-youve-ever-written-is-probably-broken) construction. MAC is performed using [Poly1305](http://cr.yp.to/mac.html) minus AES. Instead of AES, the first 32 bytes of the Salsa20 key stream are used to generate a unique MAC key for each packet. This construction was borrowed from the [NaCl](http://nacl.cr.yp.to) cryptography library where it goes by the name of "crypto_secretbox_xsalsa20poly1305."

### Why not use the ChaCha variant of Salsa20?

Salsa20 has received more direct cryptanalysis, so I decided to use that. The performance difference is almost undetectable in my testing on modern chips (e.g. Intel Core i5).