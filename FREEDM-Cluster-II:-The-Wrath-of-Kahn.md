# FREEDM Cluster II: The Wrath Of Kahn

When we last left our heroes they had narrowly escaped a nasty scrape with V'Ger, a large pile of trash that they should have ended up in. Thanks to getting a bunch of new spare computers, the team now re-assembles in a new more powerful form with more red shirts than ever.

TL;DR - New cluster!

## The New Team

The new cluster is composed of 8 nodes:

* raichu.freedm (Optiplex GX620 - P4)
* manectric.freedm (Optiplex GX620 - P4)
* galvantula.freedm (Optiplex GX620 - P4)
* zapdos.freedm (Optiplex 755 - Core 2 Duo)
* thundurus.freedm (Optiplex 755 - Core 2 Duo)
* raikou.freedm (Optiplex 755 - Core 2 Duo)
* chinchou.freedm (Raspberry Pi - ARM 700 MHz)
* voltorb.freedm (TS-7800 - ARM 700 MHz)

## Accessing The Machines

The new cluster is segmented from the main Missouri S&T network in order to try and maximize how well the network works and to make it much easier to configure. This does however make it a little harder to use. There are two methods of accessing machines: special ports, or VPN into the network.

### Access Via Ports

All external access can be done via the router for the internal network (Posted in the lab) connecting to this machine on specific ports redirects you to specific machines inside the cluster:

Note that Port 22 is the default port of ssh

r02scj7t4.device.mst.edu:xxxx

* Port 2022 -> raichu.freedm:22
* Port 2023 -> manectric.freedm:22
* Port 2024 -> galvantula.freedm:22
* Port 2025 -> zapdos.freedm:22
* Port 2026 -> raikou.freedm:22
* Port 2027 -> thundurus.freedm:22
* Port 2028 -> voltorb.freedm:22
* Port 2029 -> chinchou.freedm:22

In addition, you can use these ports for general purpose connections into the cluster

* Port 3000-3049 -> raichu.freedm:3000-3049
* Port 3050-3099 -> manectric.freedm:3000-3049
* Port 3100-3149 -> galvantula.freedm:3000-3049
* Port 3150-3199 -> zapdos.freedm:3000-3049
* Port 3200-3249 -> raiku.freedm:3000-3049
* Port 3250-3299 -> thundurus.freedm:3000-3049
* Port 3300-3349 -> voltorb.freedm:3000-3049
* Port 3350-3399 -> chinchou.freedm:3000-3049

### Access Via VPN

Alternatively, you can create a new VPN connection from your computer to the router and have your entire computer join the FREEDM cluster.