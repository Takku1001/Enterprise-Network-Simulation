# Enterprise Network Simulation

A multi-site enterprise internetwork built in **Cisco Packet Tracer** for a Computer
Networks course project — a routed serial-WAN core connecting switched access sites with
VLAN segmentation, link redundancy, and core application services.

## Topology

- **Routed core** — 5 Cisco ISR routers (`ISR4331` / `ISR4321`, R1–R6) interconnected by
  **serial WAN links** in a partial mesh with dynamic routing.
- **Access layer** — Cisco Catalyst `2960-24TT` switches, including a redundant
  S10/S11/S12 triangle using **EtherChannel** (G1–G3) and **Spanning Tree**, plus trunked
  access switches.
- **VLANs 10, 20, 40** with **inter-VLAN routing**.
- **Server farm** (`Server-PT`): **DHCP**, **DNS**, **HTTP**, and **SMTP**.

## Tech Stack

Cisco Packet Tracer 8.2.x (the `.pkt` format is version-specific; open with 8.2 or newer).

## Run

1. Install Cisco Packet Tracer 8.2+ and sign in (free Networking Academy / Skills for All account).
2. Open `enterprise-network.pkt`.
3. Use **Realtime** mode to test connectivity (e.g. ping across VLANs/sites or reach the
   servers), or **Simulation** mode to step through packets.

## Author

Muhammad Rayyan Malik
