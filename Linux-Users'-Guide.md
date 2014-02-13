# Linux Installation

1. `wget http://download.zerotier.com/ZeroTierOneInstaller-linux-x??` where ?? is **86** for 32-bit systems or **64** for 64-bit systems. To find out which you have, type `uname -m`.

2. `chmod a+x ZeroTierOneInstaller-linux-x??` from the folder where you downloaded the installer.

3. `sudo ./ZeroTierOneInstaller-linux-x??`

4. `sudo zerotier-cli info` to see if it's running. If not, try `service zerotier-one start`.

# Using ZeroTier One on Linux

See the command line interface guide.
