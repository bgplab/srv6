# Open-Source SRv6 Configuration Labs

This repository will contain _netlab_ topology files for a series of hands-on labs that will help you master Segment Routing over IPv6 (SRv6) on a platform of your choice[^PC].

You can run them on [your laptop](https://netlab.tools/install/ubuntu-vm/) (including [Apple silicon](https://blog.ipspace.net/2024/03/netlab-bgp-apple-silicon.html)), on a [local server](https://netlab.tools/install/ubuntu/), or in the [cloud](https://netlab.tools/install/cloud/).

For the moment, the website contains only pointers to the sample lab topologies in the [SRv6 examples repository](https://github.com/ipspace/srv6-examples):

**SRv6 Basics**

* [Baseline SRv6 with IS-IS](https://github.com/ipspace/srv6-examples/tree/main/1-intro/0-intro)
* [SRv6 with IS-IS](https://github.com/ipspace/srv6-examples/tree/main/1-intro/1-isis)
* [SRv6/IS-IS with LLA-Only Links](https://github.com/ipspace/srv6-examples/tree/main/1-intro/2-unnumbered)
* [Multivendor SRv6](https://github.com/ipspace/srv6-examples/tree/main/1-intro/3-multivendor)

**Services over an SRv6 Core**

* [IPv4 Islands over SRv6-Enabled IPv6 Core](https://github.com/ipspace/srv6-examples/tree/main/2-services/1-ipv4-islands)
* [IPv6 BGP-Free Core with SRv6](https://github.com/ipspace/srv6-examples/tree/main/2-services/2-bgp-free-ipv6)
* [IPv4 L3VPN over SRv6-Enabled IPv6 Core](https://github.com/ipspace/srv6-examples/tree/main/2-services/3-mpls-vpn)

See [lab documentation](https://srv6.bgplabs.net/) for more details.

[^PC]: Some assembly required: while the FRRouting container is easy to download, you might have to build a Vagrant box or a Docker container image for your platform.
