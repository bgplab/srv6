---
description: "How the Open-Source SRv6 Configuration Labs project started, and how to contribute."
---
# About the Project

With the growing number of SRv6 implementations that _netlab_ supports, I created a [set of sample SRv6 lab topologies](https://blog.ipspace.net/2026/10/srv6-examples/) to help you get started exploring the SRv6 world. Since I'd already done [BGP](https://bgplabs.net/), [IS-IS](https://isis.bgplabs.net/), [EVPN/VXLAN](https://evpn.bgplabs.net/), and [SR-MPLS](https://sr-mpls.bgplabs.net/) labs, SRv6 seemed like the obvious next step; welcome to the [Open-Source SRv6 Configuration Labs](https://srv6.bgplabs.net/) project.

For the moment, the website contains only pointers to the relevant materials; eventually, I'll turn these topologies into proper lab exercises. Stay tuned ;)

The project uses _[netlab](https://netlab.tools)_[^HT] to set up the labs. You can use [whatever networking devices](https://netlab.tools/module/srv6/#platform-support) you wish to work on, and if they happen to be supported by _netlab_, you'll get lab topology and basic device configuration for each lab set up in seconds[^XR].

You'll find the lab topology files in a [GitHub repository](https://github.com/ipspace/srv6-examples/tree/main).

Finally, complex network technologies tend to be fun[^ON], and there's always another nook to explore. If I missed one, please [open an issue](https://github.com/bgplab/srv6/issues) or a [discussion](https://github.com/bgplab/srv6/discussions), or (even better) become a contributor and submit a PR.

[^HT]: When you happen to have a Hammer of Thor handy, everything looks like a nail waiting to be hit ;)

[^XR]: Unless you love using resource hogs like IOS XR or some Junos variants.

[^ON]: Or not, depending on where you're standing ;)
