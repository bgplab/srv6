---
title: Labs Overview
description: "Hands-on SRv6 lab topologies built with netlab: SRv6 with IS-IS, LLA-only links, multivendor SRv6, and IPv4, IPv6, and L3VPN services over an SRv6 core."
---
# Open-Source SRv6 Configuration Labs

This series of hands-on labs will help you master Segment Routing over IPv6 (SRv6) on a [platform of your choice](https://netlab.tools/module/srv6/#platform-support)[^PC], including:

* Arrcus ArcOS
* Cisco IOS XE and IOS XR
* FRRouting
* Juniper vJunos
* Nokia SR Linux

[^PC]: Some assembly required: while some virtual machines or containers are easy to download, you'll have to build a Vagrant box or install a vendor-supplied Vagrant box or Docker container image for most other platforms.

For the moment, the website contains only pointers to the _[netlab](https://netlab.tools/)_ `topology.yml` files in the [SRv6 examples GitHub repository](https://github.com/ipspace/srv6-examples) (read the [usage guidelines](https://github.com/ipspace/srv6-examples/blob/main/docs/use.md) first). The topologies use FRRouting containers by default, but you can easily [change the device type](https://github.com/ipspace/srv6-examples/blob/main/docs/use.md).

## SRv6 Basics {#basic}

These topologies use a simple SRv6 network with two PE routers and a P router to explore how IS-IS advertises SRv6 locators and how the routers use them:

* [Baseline SRv6 with IS-IS](https://github.com/ipspace/srv6-examples/tree/main/1-intro/0-intro)
* [SRv6 with IS-IS](https://github.com/ipspace/srv6-examples/tree/main/1-intro/1-isis)
* [SRv6/IS-IS with LLA-Only Links](https://github.com/ipspace/srv6-examples/tree/main/1-intro/2-unnumbered)
* [Multivendor SRv6](https://github.com/ipspace/srv6-examples/tree/main/1-intro/3-multivendor)

## Services over an SRv6 Core {#services}

These topologies add hosts attached to the PE routers and use SRv6 SIDs as the next hops for BGP routes to transport IPv4, IPv6, and L3VPN traffic across an IPv6-only core:

* [IPv4 Islands over SRv6-Enabled IPv6 Core](https://github.com/ipspace/srv6-examples/tree/main/2-services/1-ipv4-islands)
* [IPv6 BGP-Free Core with SRv6](https://github.com/ipspace/srv6-examples/tree/main/2-services/2-bgp-free-ipv6)
* [IPv4 L3VPN over SRv6-Enabled IPv6 Core](https://github.com/ipspace/srv6-examples/tree/main/2-services/3-mpls-vpn)
