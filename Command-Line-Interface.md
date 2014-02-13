# Using zerotier-cli

The command line interface is installed in /usr/bin as **zerotier-cli** on Macintosh and Linux systems. To get a list of commands, run:

`sudo zerotier-cli help`

If the daemon is running, this should print something like:

    200 help help
    200 help info
    200 help listpeers
    200 help listnetworks
    200 help join <network ID>
    200 help leave <network ID>
    200 help terminate [<reason>]
    200 help updatecheck

Commands are:

* **help**: displays a list of commands and their arguments
* **info**: displays the current computer's ZeroTier address, software version, and connection status
* **listpeers**: lists currently known peer computer addresses and other information
* **listnetworks**: lists networks to which you currently belong and their status
* **join**: join a network by 16-digit network ID
* **leave**: leave a network by 16-digit network ID
* **terminate**: cause the daemon to terminate (may be automatically restarted on some systems)
* **updatecheck**: check for updates now (if this is an official build with software updates compiled in)

# Authorizing a non-privieged user

On Linux, from the home directory of the user to authorize:

    sudo cat /var/lib/zerotier-one/authtoken.secret >>.zeroTierOneAuthToken
    chmod 0600 .zeroTierOneAuthToken

The file must be owned by the user you wish to authorize as well, so if you're not that user you'll need to `sudo chown user:group .zeroTierOneAuthToken`.

On Macintosh the GUI (/Applications/ZeroTier One.app) will authorize the current user automatically if you run it and enter an administrator password. If you want to do it manually, it's just like above except the files are located in different places.

    sudo cat '/Library/Application Support/ZeroTier/One/authtoken.secret' >>'Library/Application Support/ZeroTier/One/authtoken.secret'
    chmod 0600 'Library/Application Support/ZeroTier/One/authtoken.secret'
