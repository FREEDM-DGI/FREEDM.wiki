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

The next few sections document some issues you might run into.

# I can't resolve myself!

Say you have a DGI on a host named victory-road, trying to communicate with another DGI on the same host, and it gets this error:

```
2013-Mar-19 11:39:37.207802 : PosixMain.cpp : Error(2):
	Exception caught in Broker: Could not resolve the endpoint victory-road:1870 (victory-road:1870) Are your hostnames configured correctly?
```

By default, most systems cannot resolve their own hostnames, unless, of course, you get your hostname from DHCP, in which case it could (potentially) be resolvable via DNS. But local hostname resolution is mandatory for FREEDM (and many other programs) to work. You have two options:

* Specify your own hostname in `/etc/hosts`. Some distros (e.g. Debian-based) do this for you automatically. This will suffice for static hostnames, but it will not work if you get your transient hostname from DHCP unless you add your transient hostname to `/etc/hosts` AND know that it will never change. (Alternatively, older versions of NetworkManager modify `/etc/hosts` for you.)
* Enable local hostname resolution using nss-myhostname. nss-myhostname is available on all modern distros, but not necessarily installed or enabled by default. To enable, you will have to add the module "myhostname" to the end of the hosts line in `/etc/nsswitch.conf`. (nss-myhostname has been merged into systemd 197, so on newer distros you might not need a separate package for this to work.)

Using nss-myhostname will allow you to seamlessly switch networks without losing resolvability, so we strongly recommend this approach.

# All of my DGI are on the same machine, and I can't form groups

First, a bit of background info. You actually have a few different types of hostnames. If you have systemd, run `hostnamectl` to see them all.

* static hostname, stored in `/etc/hostname` by systemd and also on Debian-based systems.
* pretty hostname, which doesn't matter. (If you have GNOME 3.6 or higher, this is what you see on the Details panel in System Settings.)
* transient/dynamic/kernel hostname, may be assigned by your network configuration (e.g. DHCP) but will otherwise be the same as your static hostname (in which case `hostnamectl` will not display it). This is the most important hostname since it is what can be resolved by Linux system calls. You can also check this with the `hostname` command or `cat /proc/sys/kernel/hostname`

Other computers on your network may be able to resolve your transient hostname via DNS provided it is distinct from your static hostname, but they cannot resolve your static hostname unless you purposefully set it to something they can resolve via DNS or else manually modify `/etc/hosts` on those machines. If you're reading this page, then you can already form groups of DGI with one DGI per host, so you've already figured out how this works and know that your transient hostname is what goes in the add-host directive in `freedm.cfg`, so that's not a problem for you. And since you read the page up to this point, you've also made sure that this hostname is resolvable locally.

So having considered all of that, you're using a static hostname (by far the most common out-of-the-box configuration) that's locally resolvable, but you can't form groups with two DGI on the same machine. This is a known bug, but we're not quite sure what's wrong. It could be a DGI bug, or a Boost bug, or even an [operating system bug](https://fedoraproject.org/wiki/Features/FixNetworkNameResolution). But we don't know how to make it work, sorry. Your only option is to change your transient hostname to something that's resolvable via DNS. This can be done easily via `hostnamectl set-hostname --transient` if you have systemd.