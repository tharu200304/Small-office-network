# SW1 — Access Switch Configuration

This reconstructed reference creates the documented VLANs, configures the uplink trunk, and assigns the management SVI. The user/server access-port numbers are intentionally not specified because they must be confirmed from the actual Packet Tracer cabling.

## Assumptions to verify

- `FastEthernet0/1` is the trunk to `R1 G0/0`.
- VLAN IDs and names match the README.
- The switch management SVI is `192.168.99.2/24` with gateway `192.168.99.1`.
- Confirm which physical switch interfaces connect to Admin, Sales, IT, and `Server0` before applying access-port commands.

```cisco
hostname SW1
no ip domain-lookup

vlan 10
 name ADMIN
!
vlan 20
 name SALES
!
vlan 30
 name IT
!
vlan 40
 name SERVERS
!
vlan 99
 name MANAGEMENT
!

interface FastEthernet0/1
 description 802.1Q trunk to R1 GigabitEthernet0/0
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30,40,99
 no shutdown
!

interface Vlan99
 description Switch management interface
 ip address 192.168.99.2 255.255.255.0
 no shutdown
!
ip default-gateway 192.168.99.1
```

After confirming the actual access-port map, configure each end-device port in the correct VLAN. For example, replace `<PORT>` with a verified interface such as `FastEthernet0/2`:

```cisco
interface <PORT>
 description <connected device and department>
 switchport mode access
 switchport access vlan <10|20|30|40>
 spanning-tree portfast
 no shutdown
```

Save the running configuration in Packet Tracer with:

```text
copy running-config startup-config
```
