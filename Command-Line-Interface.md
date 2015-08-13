# Using zerotier-cli

The command line interface is installed as **zerotier-cli** on Macintosh, Linux, and BSD.

On Windows systems the command line interface can be invoked from an administrator-privileged command prompt using the **-q** option of the **zerotier-one_x86.exe** or **zerotier-one_x64.exe** binaries ("-q \<command\>" instead of just the command). These can be found in **C:\\ProgramData\\ZeroTier\\One**.

To get a list of commands, run:

`sudo zerotier-cli help`

If the daemon is running, this should print something like:

    200 help help
    200 help info
    200 help listpeers
    200 help listnetworks
    200 help join <network ID>
    200 help leave <network ID>
    200 help terminate [<reason>]

Commands are:

* **help**: displays a list of commands and their arguments
* **info**: displays the current computer's ZeroTier address, software version, and connection status
* **listpeers**: lists currently known peer computer addresses and other information
* **listnetworks**: lists networks to which you currently belong and their status
* **join**: join a network by 16-digit network ID
* **leave**: leave a network by 16-digit network ID
* **terminate**: cause the daemon to terminate (may be automatically restarted on some systems)

If a path such as **/status** or **/network** is specified instead of a command, that path is fetched from the API and the raw JSON result is printed. Raw JSON can also be shown with the **-J** option.

# Join Earth

You can join Earth by running (on Linux and Mac) `sudo zerotier-cli join 8056c2e21c000001`. (Earth is a public virtual network, meaning that it has no access control and allows anyone to join. Make sure your system is up to date and you have no unprotected network services listening.)  See [README.md](https://github.com/zerotier/ZeroTierOne/#zerotier-one---ethernet-virtualization) for more details.

# Authorizing a non-privileged user

On Linux, from the home directory of the user to authorize:

    sudo cat /var/lib/zerotier-one/authtoken.secret >>.zeroTierOneAuthToken
    chmod 0600 .zeroTierOneAuthToken

The file must be owned by the user you wish to authorize as well, so if you're not that user you'll need to `sudo chown user:group .zeroTierOneAuthToken`.

On Macintosh the GUI (/Applications/ZeroTier One.app) will authorize the current user automatically if you run it and enter an administrator password. If you want to do it manually, it's just like above except the files are located in different places.

    sudo cat '/Library/Application Support/ZeroTier/One/authtoken.secret' >>'Library/Application Support/ZeroTier/One/authtoken.secret'
    chmod 0600 'Library/Application Support/ZeroTier/One/authtoken.secret'