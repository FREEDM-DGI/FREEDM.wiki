So you already know how to configure the DGI and run a power simulation using either PSCAD or the RTDS. Great. Now you want to figure out how to run multiple DGI on the same computer, to maximize the number of DGI your cluster can support.

_Keep in mind that running multiple DGI per machine will affect timings._ The provided timings.cfg files are designed with one DGI per host in mind. If you've got a TS-7800 in a group with Intel Core 2 machines, the TS-7800 is not the one that should be running two DGI at once.

To get multiple DGI on the same machine, copy your PosixBroker executable and the /config directory to a new location on that machine, then set up the second DGI to use a different port than the first and make sure all of its peers know about the different port. Here are example configuration files for a three node group, with two DGI on one computer and the third on another:

```
# Portion of freedm.cfg for zapdos.freedm DGI #1

add-host=zapdos.freedm:50001
add-host=raikou.freedm:50000

address=0.0.0.0
port=50000
```

```
# Portion of freedm.cfg for zapdos.freedm DGI #2

add-host=zapdos.freedm:50000
add-host=raikou.freedm:50000

address=0.0.0.0
port=50001
```

```
# Portion of freedm.cfg for DGI on raikou.freedm

add-host=zapdos.freedm:50000
add-host=zapdos.freedm:50001

address=0.0.0.0
port=50000
```

Since the hostname you choose is the unique identifier of the DGI in its group, it has to be specified exactly the same in each DGI's configuration file and each DGI in the group must be able to resolve the hostname to the same host. This implies that localhost is NEVER a valid hostname in an add-host directive. It won't work for groups on multiple machines, and it won't even work for groups where each DGI is on the same machine since you don't get to specify the hostname that the DGI uses for itself.

If you accept a transient hostname via DHCP, then you should have everything working at this point. The next few sections document some issues you might run into otherwise.

# I can't resolve myself!

Say you have a DGI on a host named victory-road, trying to communicate with another DGI on the same host, and it gets this error:

```
2013-Mar-19 11:39:37.207802 : PosixMain.cpp : Error(2):
	Exception caught in Broker: Could not resolve the endpoint victory-road:1870 (victory-road:1870) Are your hostnames configured correctly?
```

By default, most systems cannot resolve their own hostnames, unless, of course, you get your hostname from DHCP, in which case it can be resolved via DNS. But local hostname resolution is mandatory for FREEDM (and many other programs) to work. You have two options:

* Specify your own hostname in `/etc/hosts`. Some distros (e.g. Debian-based) do this for you automatically. This will suffice for static hostnames, but it will not work if you get your transient hostname from DHCP unless you add your transient hostname to `/etc/hosts` and know that it will never change.
* Recommended: Enable local hostname resolution using nss-myhostname. nss-myhostname is available on all modern distros, but not necessarily installed or enabled by default. (It has been merged into the systemd trunk as of systemd 197, so if you have systemd 197 or higher then you probably already have nss-myhostname.) To enable, you will have to add the module "myhostname" to the end of the hosts line in `/etc/nsswitch.conf`. 

# I can't form groups

You actually have a few different types of hostnames. If you have systemd, run `hostnamectl` to see them all.

* static hostname, stored in `/etc/hostname` on systemd- and Debian-based systems.
* pretty hostname that doesn't matter. If you have GNOME 3.6. or higher, this is what you see on the Details panel in System Settings.
* transient/dynamic/kernel hostname, may be assigned by your network configuration (e.g. DHCP) but will otherwise be the same as your static hostname (in which case `hostnamectl` will not display it). This is the most important hostname since it is what can be resolved by Linux system calls. You can also check this with the `hostname` command.

Other computers on your network can generally resolve your transient hostname via DNS provided it is distinct from your static hostname, but they cannot resolve your static hostname unless you purposefully set it to something they can resolve via DNS, or manually modify `/etc/hosts` on those machines. If you're reading this page, then you can already form groups of DGI with one DGI per host, so you've already figured out how this works and know that your transient hostname is what goes in the add-host directive in `freedm.cfg`. And since you read the page up to this point, you've made sure that this hostname is resolvable locally (which it probably isn't, if it's the same as your static hostname).

You might find that the DGI fail to form groups. _This is a bug_. It could be a DGI bug, or a Boost bug, or even an [operating system bug.](https://fedoraproject.org/wiki/Features/FixNetworkNameResolution). But we don't know how to make it work, sorry. You'll have to accept a hostname via DHCP. [todo: SAY HOW TO DO THAT]