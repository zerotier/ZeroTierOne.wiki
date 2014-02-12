### How secure is my traffic?

### Can you read the traffic I send over the network?

No, since we don't have your private key. It may sometimes be relayed through our servers (only before a P2P link is made or if one cannot be established) but all we can see is _that_ you are communicating and a little bit of information like packet sizes. Packet content just looks like encrypted gobbledegook to us or anyone else monitoring your connection.

## Part 2: Really Geeky Technical Stuff

### What algorithms does ZeroTier One use and how does it use them?

Cryptographic key exchange is performed using [Curve25519](http://cr.yp.to/ecdh.html), a 256-bit elliptic curve key agreement algorithm. Digital signatures use its relative, [ed25519](http://ed25519.cr.yp.to). Both of these were designed by [D. J. Bernstein](http://cr.yp.to/djb.html) and are well regarded within the crypto community, but are not NIST standardized. They were chosen due to their security, speed, and the simplicity and portability of their hardware implementations.

Another DJB algorithm is used for actual data encryption: [Salsa20](http://en.wikipedia.org/wiki/Salsa20). ZeroTier One uses it in 12-round reduced-round mode, which is faster than a full 20 rounds and is [still considered very secure](http://en.wikipedia.org/wiki/Salsa20#Cryptanalysis) according to the current state of the art in cryptanalysis. The cipher is used in an authenticated mode with a proper [encrypt-then-MAC](http://tonyarcieri.com/all-the-crypto-code-youve-ever-written-is-probably-broken) construction. MAC is performed using [Poly1305](http://cr.yp.to/mac.html) minus AES. Instead of AES, the first 32 bytes of the Salsa20 key stream are used to generate a unique MAC key for each packet. This construction was borrowed from the [NaCl](http://nacl.cr.yp.to) cryptography library which contains these algorithms (it's called _crypto_secretbox_xsalsa20poly1305_ there).
