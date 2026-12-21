<a href="https://engineeredbytop-g.github.io/network/">
  <picture>
    <source media="(prefers-reduced-motion: reduce) and (max-width: 940px)" srcset="https://raw.githubusercontent.com/EngineeredByTop-G/EngineeredByTop-G/main/work/network-small-still.webp">
    <source media="(prefers-reduced-motion: reduce)" srcset="https://raw.githubusercontent.com/EngineeredByTop-G/EngineeredByTop-G/main/work/network-wide-still.webp">
    <source media="(max-width: 940px)" srcset="https://raw.githubusercontent.com/EngineeredByTop-G/EngineeredByTop-G/main/work/network-small.webp">
    <img src="https://raw.githubusercontent.com/EngineeredByTop-G/EngineeredByTop-G/main/work/network-wide.webp" width="100%" alt="Network HQ. Which gateway takes over?">
  </picture>
</a>

# Network HQ

[**Switch gateways**](https://engineeredbytop-g.github.io/network/) · [Try this call](https://engineeredbytop-g.github.io/on-call/#network) · [All projects](https://engineeredbytop-g.github.io/) · [Gowtham Gowda Nagaraju](https://github.com/EngineeredByTop-G)

I designed a Packet Tracer network for a financial headquarters with about 450 users across five departments. The simulation uses representative endpoints. It answers two questions I wanted to test together. Can the office stay connected when a gateway fails? Can guests and trading staff still reach only the networks they should?

## Follow a packet

| Layer | What happens |
| --- | --- |
| Access | Four access switches and two wireless access points place devices into eight VLANs. |
| Distribution | Two switches route between VLANs. Access lists separate guest and corporate traffic, and restrict Trading from Finance and HR. |
| Core | Two core switches advertise routes through OSPF area 0. Equal-cost paths provide a second way through the core. |

## The failure I tested

I ran a continuous ping and took DIST1 offline. **Three replies were lost** before DIST2 became active. The client kept its virtual gateway address. Restoring DIST1 verified the return path. That brief interruption is visible in the experiment.

## Inspect the evidence

[Open the Packet Tracer file](Financial%20HQ.pkt) · [Technical report](Financial_Firm_Project_Report.pdf) · [Build guide](Build_Guide.pdf)

Open the topology in Cisco Packet Tracer 8.2.2. Start with the address and port tables on pages 2–3 of the guide. Reproduce the core checks on pages 24–25, then follow the failover demonstration on page 34. Use a working copy for changes.

Page 24 of the technical report records 16 passing checks. The browser model illustrates that recorded result. It does not run Packet Tracer.

| Checks | What the report records |
| --- | --- |
| 1–4 | Local connectivity, inter-VLAN routing, guest isolation and the Trading boundary |
| 5–8 | Gateway interruption, takeover and restoration, OSPF adjacency and equal-cost routes |
| 9–12 | DHCP relay, LACP aggregation, time synchronisation and port security |
| 13–16 | Management access, port shutdown, DHCP snooping and ARP inspection |

## Scope

This was a Computer Networking and Cyber Security project at London Metropolitan University. The endpoint count, timings and control behaviour belong to the simulator. Page 25 discusses the limits of translating them to a production network.
