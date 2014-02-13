# Linux Installation

1. `wget http://download.zerotier.com/ZeroTierOneInstaller-linux-x??` where ?? is **86** for 32-bit systems or **64** for 64-bit systems. To find out which you have, type `uname -m`.

2. `chmod a+x ZeroTierOneInstaller-linux-x??` from the folder where you downloaded the installer.

3. `sudo ./ZeroTierOneInstaller-linux-x??`

4. `sudo zerotier-cli info` to see if it's running. If not, try `service zerotier-one start`.

# Using ZeroTier One on Linux

See the command line interface guide.

# Linux Gotchas

* If you cannot join networks, check to make sure the **tun** kernel module is available or tun/tap support is compiled into the kernel.

* Make sure your local firewall permits at a minimum UDP traffic to and from local port 9993.

* Depending on your distribution and system configuration, some users may have issues with SELinux preventing the zerotier-one daemon from talking to the network or opening and configuring network tap devices. Right now you're on your own here, though in the future we may have baked-in support for SELinux configuration.
