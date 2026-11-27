# Small Office Network — Cisco Packet Tracer

A simulated small-office network built with Cisco Packet Tracer. It separates departments into VLANs, provides inter-VLAN routing and DHCP through a Cisco 2911 router, and uses NAT to reach a simulated ISP.

## Topology

- Cisco 2911 router (`R1`)
- Cisco 2960 switch (`SW1`)
- Cisco 2911 simulated ISP router (`ISP`)
- Department PCs and a server

![Small office network topology](Project%20Images/Screenshot%202026-11-27%20215511.png)

`R1 G0/0` connects to `SW1 Fa0/1` as an 802.1Q trunk. `R1 G0/1` connects to `ISP G0/0`.

## VLANs and IP addressing

| VLAN | Department | Network | Default gateway |
|---:|---|---|---|
| 10 | Admin | `192.168.10.0/24` | `192.168.10.1` |
| 20 | Sales | `192.168.20.0/24` | `192.168.20.1` |
| 30 | IT | `192.168.30.0/24` | `192.168.30.1` |
| 40 | Servers | `192.168.40.0/24` | `192.168.40.1` |
| 99 | Management | `192.168.99.0/24` | `192.168.99.1` |

The server uses the static address `192.168.40.10/24`. The switch management SVI uses `192.168.99.2/24`.

## Features

- VLAN-based department separation
- Router-on-a-stick inter-VLAN routing
- DHCP pools for the VLANs
- NAT overload on `R1` for the office networks
- A simulated ISP link using `203.0.113.0/30`
- Connectivity checks using ping

## Testing

Connectivity was verified with ping tests between PCs, their VLAN gateways, the server, and the simulated ISP test address.

> **Note:** `8.8.8.8` is configured as a loopback address on the simulated ISP router for this lab. It represents a reachable test destination; this Packet Tracer topology does not provide real internet access.

## Open the project

Open the `.pkt` file in Cisco Packet Tracer. Device configurations are included in the Packet Tracer project.
