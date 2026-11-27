# ISP — Simulated ISP Router Configuration

This reconstructed reference configures the ISP-facing link and the loopback test address described in the README. It is not a verbatim `show running-config` export.

## Assumptions to verify

- `ISP GigabitEthernet0/0` connects to `R1 GigabitEthernet0/1`.
- The WAN host addresses are `203.0.113.2/30` on ISP and `203.0.113.1/30` on R1.
- `8.8.8.8/32` is configured as a loopback test destination. It is not a real internet service.

```cisco
hostname ISP
no ip domain-lookup

interface GigabitEthernet0/0
 description WAN link to R1 GigabitEthernet0/1
 ip address 203.0.113.2 255.255.255.252
 no shutdown
!
interface Loopback0
 description Simulated reachability test destination
 ip address 8.8.8.8 255.255.255.255
!
```

Save the running configuration in Packet Tracer with:

```text
copy running-config startup-config
```
