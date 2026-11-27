# Small Office Network — Requirements

## 1. Purpose

Define the functional and operational requirements for the small-office network lab implemented in Cisco Packet Tracer. The lab demonstrates departmental VLAN segmentation, centralized routing and DHCP, and a routed connection to a simulated ISP.

## 2. Scope

The project includes an office router, an access switch, three departmental PCs, a server, and a simulated ISP router. It covers IPv4 addressing, VLANs, inter-VLAN routing, DHCP, NAT overload, and basic connectivity testing.

This is a simulator-based learning project. It does not provide real internet access or a complete production security design.

## 3. Network devices

| Device | Model / role | Responsibility |
|---|---|---|
| `R1` | Cisco 2911 office router | VLAN gateways, DHCP, inter-VLAN routing, NAT, and default route |
| `SW1` | Cisco 2960-24TT access switch | VLAN membership, trunking, and switch management |
| `ISP` | Cisco 2911 simulated ISP router | WAN peer and loopback test destination |
| `Admin`, `Sales`, `IT` | Department PCs | DHCP clients and connectivity test endpoints |
| `Server0` | Server-PT | Static host in the Servers VLAN; DHCP advertises it as the DNS server |

## 4. Functional requirements

### 4.1 VLAN segmentation

The switch and router shall support the following VLANs and IPv4 networks:

| VLAN | Purpose | Network | Gateway |
|---:|---|---|---|
| 10 | Admin | `192.168.10.0/24` | `192.168.10.1` |
| 20 | Sales | `192.168.20.0/24` | `192.168.20.1` |
| 30 | IT | `192.168.30.0/24` | `192.168.30.1` |
| 40 | Servers | `192.168.40.0/24` | `192.168.40.1` |
| 99 | Management | `192.168.99.0/24` | `192.168.99.1` |

`R1` shall route between these networks using 802.1Q subinterfaces. The link from `R1 G0/0` to `SW1 Fa0/1` shall be a trunk permitting VLANs 10, 20, 30, 40, and 99.

`SW1` access-port assignments shall match the saved configuration:

| Switch ports | Access VLAN |
|---|---:|
| `Fa0/2`–`Fa0/5` | 10 |
| `Fa0/6`–`Fa0/10` | 20 |
| `Fa0/11`–`Fa0/14` | 30 |
| `Fa0/15`–`Fa0/18` | 40 |
| `Fa0/23`–`Fa0/24` | 99 |

### 4.2 DHCP and static addressing

- `R1` shall provide DHCP pools for VLANs 10, 20, 30, 40, and 99.
- Each pool shall supply the corresponding VLAN gateway and DNS server address `192.168.40.10`.
- Addresses `192.168.<VLAN>.1` through `192.168.<VLAN>.20` shall be excluded from each pool.
- `Server0` shall use static address `192.168.40.10/24` with gateway `192.168.40.1`.
- `SW1` shall use management SVI address `192.168.99.2/24` and default gateway `192.168.99.1`.

### 4.3 WAN connectivity and NAT

- `R1 G0/1` shall connect to `ISP G0/0` over `203.0.113.0/30`.
- `R1 G0/1` shall use `203.0.113.2/30`; `ISP G0/0` shall use `203.0.113.1/30`.
- `R1` shall use `203.0.113.1` as its default-route next hop.
- `R1` shall translate the configured office subnets using NAT overload on `GigabitEthernet0/1`.
- `ISP Loopback0` shall use `8.8.8.8/32` as a simulated reachability test target.

## 5. Verification requirements

The completed Packet Tracer lab shall allow an operator to verify that:

1. The Admin, Sales, and IT PCs receive addresses from their respective DHCP networks with the expected default gateways.
2. Each PC can ping its local VLAN gateway.
3. Devices in different office VLANs can communicate through `R1`.
4. Office clients can reach `Server0` at `192.168.40.10`.
5. Office clients can reach the simulated ISP loopback at `8.8.8.8` through the WAN link and NAT.
6. The switch management SVI is reachable at `192.168.99.2` from the management network.

## 6. Documentation and deliverables

- The editable Packet Tracer topology shall be saved as `Packet_tracer_file.pkt`.
- The current device running-config outputs shall be available as Markdown files in `configs/`.
- The `README.md` shall describe the topology, addressing, operation, and limitations.
- Device configurations and the Packet Tracer project shall be saved after changes.

## 7. Constraints and limitations

- `203.0.113.0/30` is a documentation subnet used for the simulated WAN link.
- `8.8.8.8` is a loopback address on the simulated ISP router, not a real public internet endpoint in this lab.
- Although DHCP advertises `192.168.40.10` as DNS, the presence of a running DNS service on `Server0` is not established by the router and switch configuration exports.
- VLAN separation is not a substitute for firewall policies, access-control lists, or other production security controls.
