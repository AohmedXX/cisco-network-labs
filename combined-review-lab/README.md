# Combined Review Lab

One Cisco Packet Tracer file with **7 scenarios in a single workspace**, built as a hands-on review of routing and switching fundamentals. Every scenario is ping-verified working.

![Combined review lab topology](combined-review-lab.png)

## Scenarios

| # | Scenario | What it covers |
|---|---|---|
| 1 | VLSM + Static Routing | 192.168.50.0/24 split into /26, /27, /28 and /29 subnets across two routers, four switches and eight PCs |
| 2 | IPv6 | One router serving three 2001:DB8::/64 networks |
| 3 | VLAN + Router-on-a-Stick | VLAN 10, 20 and 30 with 802.1Q subinterfaces and trunking |
| 4 | EtherChannel + VTP | Two switches linked with LACP (channel-group 1, mode active) over a trunk, with VTP (domain WE, server/client) distributing VLAN 10 (HR) and 20 (Sales) |
| 5 | AD in Action — Static vs RIP | Administrative Distance experiment (details below), over a serial link with clock rate |
| 6 | RIP | Two routers exchanging 192.168.1.0/24 and 192.168.2.0/24 |
| 7 | OSPF | Two-router OSPF and a three-router OSPF triangle (Area 0) connecting 192.168.1.0/24 to 192.168.4.0/24 |

## AD in Action — Static vs RIP

The experiment: configure RIP and a static route to the **same destination** on the same router, then watch which one wins the routing table.

- Static route AD = **1**, RIP AD = **120**, so the static route wins and shows as **S** in `show ip route`.
- Remove the static route and the RIP route (**R**) appears immediately.
- Add the static route back with AD **200** (a floating static route) and RIP wins again, because 120 < 200.

Note: with a single path between the routers this demonstrates route *selection*, not real backup — a true floating-static backup needs a second, different path.

The two routers in this scenario are linked with a **serial connection** (`clock rate 2000000` on the DCE side).

## How to open

1. Install Cisco Packet Tracer v8.2.2.
2. Open [`combined-review-lab.pkt`](combined-review-lab.pkt).
3. Each scenario sits in its own area of the workspace with a title above it. Ping across each topology to verify, and use `show ip route` on the AD scenario routers to repeat the experiment.

## About

Built by **Ahmed Abdel-Nasser Rady**, network engineering student at WE School for Applied Technology (expected graduation: 2028). Part of the [Cisco Network Labs](../README.md) collection.
