# Company Network Lab (Cisco Packet Tracer)

A two-site company network: a head office with five VLANs and a branch connected over a routed WAN link, with internet access through an ISP router.

![Topology](topology.png)

## What it covers

- VLSM addressing plan
- VLANs, 802.1Q trunking and inter-VLAN routing (router-on-a-stick)
- Rapid PVST+ with a redundant switch link and a chosen root bridge
- Single-area OSPF, a static default route and `default-information originate`
- DHCP and DNS
- NAT overload (PAT)
- An extended ACL that limits guests to DHCP, DNS and the internet
- Hardening: SSH from the Admin VLAN only, port security, PortFast with BPDU guard, unused ports shut down, unused native VLAN

## Addressing

| Network | VLAN | Subnet | Gateway |
|---|---|---|---|
| Staff | 20 | 192.168.100.0/25 | 192.168.100.1 |
| Guest | 30 | 192.168.100.128/26 | 192.168.100.129 |
| Admin | 10 | 192.168.100.192/27 | 192.168.100.193 |
| Servers | 40 | 192.168.100.224/28 | 192.168.100.225 |
| Management | 99 | 192.168.100.240/29 | 192.168.100.241 |
| Branch LAN | - | 192.168.101.0/26 | 192.168.101.1 |
| R1 to R2 | - | 10.0.0.0/30 | - |
| R1 to ISP | - | 203.0.113.0/30 | 203.0.113.1 |
| Public web server | - | 198.51.100.0/24 | 198.51.100.1 |

## Build it

**Devices:** 3 x 2911 router (R1-HQ, R2-Branch, ISP), 3 x 2960 switch (SW1, SW2, SW3), 2 x Server (SRV-HQ, WEB), 4 x PC.

**Cabling**

| From | Port | To | Port | Cable |
|---|---|---|---|---|
| R1-HQ | G0/0 | SW1 | G0/1 | straight-through |
| R1-HQ | G0/1 | R2-Branch | G0/1 | cross-over |
| R1-HQ | G0/2 | ISP | G0/0 | cross-over |
| ISP | G0/1 | WEB | Fa0 | cross-over |
| SW1 | F0/23 | SW2 | F0/23 | cross-over |
| SW1 | F0/24 | SW2 | F0/24 | cross-over |
| SRV-HQ | Fa0 | SW1 | F0/1 | straight-through |
| PC-Admin | Fa0 | SW2 | F0/1 | straight-through |
| PC-Staff | Fa0 | SW2 | F0/2 | straight-through |
| PC-Guest | Fa0 | SW2 | F0/3 | straight-through |
| R2-Branch | G0/0 | SW3 | G0/1 | straight-through |
| PC-Branch | Fa0 | SW3 | F0/1 | straight-through |

**Configuration:** paste each file from [`configs/`](configs) into the matching device CLI. SW3 needs no configuration.

**Servers**

| Server | IP | Mask | Gateway | Services |
|---|---|---|---|---|
| SRV-HQ | 192.168.100.226 | 255.255.255.240 | 192.168.100.225 | DNS, HTTP |
| WEB | 198.51.100.10 | 255.255.255.0 | 198.51.100.1 | HTTP |

DNS A records on SRV-HQ: `intranet.lab` = 192.168.100.226 and `www.example.com` = 198.51.100.10.

All PCs use DHCP.

## Verify

| From | Test | Expected |
|---|---|---|
| Each PC | `ipconfig` | An address from its own subnet |
| PC-Staff | `ping 192.168.100.226` | Success |
| PC-Branch | browse `http://intranet.lab` | Page loads (OSPF, DNS) |
| PC-Staff | browse `http://www.example.com` | Page loads (NAT) |
| PC-Guest | browse `http://www.example.com` | Page loads |
| PC-Guest | `ping 192.168.100.226` | Fails (ACL) |
| PC-Guest | browse `http://intranet.lab` | Fails (ACL) |
| PC-Admin | `ssh -l admin 192.168.100.193` | Success |
| PC-Staff | `ssh -l admin 192.168.100.1` | Refused |
| R1-HQ | `show ip ospf neighbor` | FULL with 2.2.2.2 |
| R2-Branch | `show ip route` | `O*E2 0.0.0.0/0` |
| R1-HQ | `show ip nat translations` | Entries after web tests |
| SW2 | `show spanning-tree vlan 10` | Fa0/24 is `Altn BLK` |
| SW2 | shut down Fa0/23, then ping again | Traffic moves to Fa0/24 |

## Troubleshooting exercises

| Break it | Symptom | Where to look |
|---|---|---|
| R1 `g0/1`: `no ip nat inside` | Only the branch loses internet | `show ip nat translations` |
| R2 OSPF: `no network 192.168.101.0 0.0.0.63 area 0` | Branch reaches nothing, neighbor stays FULL | `show ip route` on R1 |
| SW1 `g0/1`: `switchport trunk allowed vlan remove 30` | Guests get no DHCP address | `show interfaces trunk` |

## Note

Usernames and passwords in the configs are for this lab only.
