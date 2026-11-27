# Small Office Network — Cisco Packet Tracer

A Cisco Packet Tracer lab that models a small office network with separate departmental VLANs, centralized routing and DHCP, and a simulated ISP connection. The design demonstrates how a small organization can segment local devices and route traffic between internal networks.

## Project contents

- [`Packet_tracer_file.pkt`](Packet_tracer_file.pkt) — the editable Packet Tracer topology and device configurations.
- [`Project Images/Screenshot 2026-11-27 215511.png`](Project%20Images/Screenshot%202026-11-27%20215511.png) — a screenshot of the topology.
- [`configs/`](configs/) — Markdown configuration references for `R1`, `SW1`, and `ISP`.

The files in `configs/` are reconstructed examples based on the addressing and topology documented here, not verbatim exports from the Packet Tracer devices. Check the assumptions and port assignments in each file against the `.pkt` project before applying commands.

## Topology

The topology contains a Cisco 2911 office router (`R1`), a Cisco 2960-24TT switch (`SW1`), a Cisco 2911 simulated ISP router (`ISP`), three departmental PCs, and a server.

![Small office network topology](Project%20Images/Screenshot%202026-11-27%20215511.png)

The office router connects to the switch over an 802.1Q trunk and connects separately to the simulated ISP. The office PCs and server attach to the access switch. Router-on-a-stick subinterfaces on `R1` provide the default gateway for each routed VLAN.

| Connection | Purpose |
|---|---|
| `R1 G0/0` — `SW1 Fa0/1` | 802.1Q trunk carrying the office VLANs |
| `R1 G0/1` — `ISP G0/0` | Routed WAN link to the simulated ISP |
| `SW1` — Admin, Sales, and IT PCs | End-user access ports in their respective VLANs |
| `SW1` — `Server0` | Server access port in the Servers VLAN |

## VLANs and IP addressing

Each VLAN uses a separate `/24` subnet. The router's VLAN subinterface is the default gateway shown below.

| VLAN | Name / purpose | Subnet | Default gateway |
|---:|---|---|---|
| 10 | Admin | `192.168.10.0/24` | `192.168.10.1` |
| 20 | Sales | `192.168.20.0/24` | `192.168.20.1` |
| 30 | IT | `192.168.30.0/24` | `192.168.30.1` |
| 40 | Servers | `192.168.40.0/24` | `192.168.40.1` |
| 99 | Management | `192.168.99.0/24` | `192.168.99.1` |

`Server0` is statically addressed as `192.168.40.10/24`. The switch management SVI is `192.168.99.2/24`. The routed WAN link uses the documentation subnet `203.0.113.0/30`.

## How it works

1. A PC obtains its IPv4 configuration from the DHCP pool for its VLAN.
2. The PC sends traffic for other subnets to its VLAN gateway on `R1`.
3. `R1` routes between VLANs using 802.1Q subinterfaces; the trunk carries the tagged traffic between `R1` and `SW1`.
4. For traffic leaving the office, `R1` uses NAT overload (PAT) on the ISP-facing interface and forwards it toward `ISP`.
5. The simulated ISP provides a loopback test destination at `8.8.8.8`.

## Features demonstrated

- Departmental segmentation using VLANs 10, 20, and 30
- Dedicated server and switch-management VLANs (40 and 99)
- 802.1Q trunking between the access switch and router
- Router-on-a-stick inter-VLAN routing
- DHCP addressing for office VLANs
- Static addressing for the server and switch management interface
- NAT overload toward a simulated ISP
- Basic reachability checks with ICMP ping

## Open and use the lab

1. Install and launch Cisco Packet Tracer.
2. Open `Packet_tracer_file.pkt`.
3. Wait for the topology links to come up. If needed, use each device's **CLI** tab to inspect its configuration.
4. From a PC, check that it has an address in the expected subnet and that its default gateway matches the table above.
5. Use the PC command prompt to ping its default gateway, `Server0` (`192.168.40.10`), and the simulated ISP test address (`8.8.8.8`).
6. To verify inter-VLAN routing, test communication between PCs in different VLANs. To verify the WAN path, test the ISP loopback destination.

The project configurations are saved in the `.pkt` file. After making configuration changes in Packet Tracer, save the device configurations to startup configuration and save the Packet Tracer file.

## Scope and limitations

This is a simulator-based learning project, not a production-ready network design. The `203.0.113.0/30` WAN subnet is reserved for documentation, and `8.8.8.8` is configured as a loopback address on the simulated ISP router. It is only a lab reachability target: this topology does not provide real internet access.

The lab demonstrates basic VLAN separation, but it does not document or implement a comprehensive security policy. VLANs alone should not be treated as a substitute for firewall rules, access-control lists, or other production security controls.
