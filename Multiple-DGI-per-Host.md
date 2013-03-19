So you already know how to configure the DGI and run a power simulation using either PSCAD or the RTDS. Great. Now you want to figure out how to run multiple DGI on the same computer, to maximize the number of DGI your cluster can support.

The theory is simple: copy your PosixBroker executable and the /config directory to a new location, then set up the second DGI to use a different port than the first and make sure all of its peers know about the different port. Here are example configuration files for a three node group, with two DGI on one computer and the third on another:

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

The other issue you might run into is if you cannot resolve your own hostname, in which case you'll wind up with nice errors like this:

```
2013-Mar-19 11:39:37.207802 : PosixMain.cpp : Error(2):
	Exception caught in Broker: Could not resolve the endpoint victory-road:1870 (victory-road:1870) Are your hostnames configured correctly?
```

Local hostname resolution is mandatory for FREEDM to function. You have two options:

* Specify your own hostname in `/etc/hosts`. Some distros (e.g. Debian-based) do this for you automatically. This will suffice for static hostnames, but it will not work if you get a transient hostname from DHCP unless you add your transient hostname to `/etc/hosts` and know that it will never change.
* Recommended: enable local hostname resolution using nss-myhostname and not worry about it. nss-myhostname is available on all modern distros, but not necessarily installed or enabled by default. (It has been merged into the systemd trunk as of systemd 197, so if you have systemd 197 or higher then you probably already have nss-myhostname.) To enable, you will have to add the module "myhostname" to the end of the hosts line in `/etc/nsswitch.conf`. 

Even still, you might find that the DGI fail to form groups. The cause of this is still under investigation. Try using a hostname that can be resolved via DNS. For example, victory-road is my static hostname but that cannot be resolved via DNS; however, r01msc8cc.device.mst.edu will work.

_Keep in mind that running multiple DGI per machine will affect timings._ The provided timings.cfg files are designed with one DGI per host in mind. If you've got a TS-7800 in a group with Intel Core 2 machines, the TS-7800 is not the one that should be running two DGI at once.