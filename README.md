<p align="right"><a href="README.es.md">Español</a></p>

<h1 align="center">Remote access IPsec VPN with IKEv2, FortiGate and FortiClient for Windows</h1>

[Video](https://youtu.be/2H8e8zFij4A) · [Technical report (PDF)](docs/technical-report.en.pdf) · [Device configurations](scripts/)

> The screenshots come from the original lab. Identifying details have been masked in this edition.

FortiClient on Windows Server connects to FortiGate through `port1`. The client receives `10.25.84.10` from the VPN pool and reaches PC-B on the internal LAN through `port3`.

## Contents

1. [Overview](#overview)
2. [Lab objective](#lab-objective)
3. [GNS3 topology](#gns3-topology)
4. [Repository structure](#repository-structure)
5. [Concepts used](#concepts-used)
6. [IP addressing](#ip-addressing)
7. [VPN Parameters](#vpn-parameters)
8. [Configuration](#configuration)
9. [Packet flow](#packet-flow)
10. [Connectivity tests](#connectivity-tests)
11. [Verification commands](#verification-commands)
12. [Expected result](#expected-result)
13. [Result](#result)

## Overview

This repository contains the documentation, evidence and supporting scripts for an **IPsec IKEv2 client-to-site VPN** using FortiGate and FortiClient.

The Windows Server client is outside the internal network. When the VPN connects, the client receives a virtual address from the remote access pool. FortiGate routes traffic between the pool and LAN B.

```text
VPN client: 10.25.84.10
LAN B:      192.168.45.0/24
PC-B:       192.168.45.10
```

## Lab objective

The aim of this lab is to configure and demonstrate an IPsec IKEv2 client-to-site VPN.

- A GNS3 topology with a remote client, ISP, FortiGate and internal LAN.
- WAN, LAN and management interfaces on FortiGate.
- Static routes for return traffic to the remote client network.
- Address objects for the internal LAN and VPN pool.
- A dial-up IPsec IKEv2 tunnel for FortiClient.
- Firewall policies in both directions between the VPN and LAN B.
- FortiClient configured with IKEv2, Mode Config and a pre-shared key.
- Connectivity checks using `ping`, `ipconfig`, `tracert` and `trace`.

## GNS3 topology

```text
ClientesWindows --- SW-A --- ISP --- FortiGate-1 --- SW-B --- PC-B
```

![General topology](images/01_topologia_gns3.png)

In this topology, **ClientesWindows** is the remote machine running FortiClient. The **ISP** router simulates the transit network between the client and FortiGate. **FortiGate-1** accepts the VPN on WAN interface `port1` and provides access to **LAN B** through `port3`. **PC-B** is the internal resource that the VPN client needs to reach.

## Repository structure

| Folder | Lab material |
| --- | --- |
| [`scripts/`](scripts/) | Transit configurations for the ISP, SW-A and SW-B. The FortiGate and FortiClient settings are documented step by step in the screenshots. |
| [`images/`](images/) | Topology and lab evidence. The guide includes 13 images alongside the steps they illustrate. |
| `docs/` | Technical report linked at the top of the guide and a Spanish translation of the license. |

### Files by device

- **ISP** · [`ISP_config.txt`](scripts/ISP_config.txt)
- **SW-A** · [`SW-A_config.txt`](scripts/SW-A_config.txt)
- **SW-B** · [`SW-B_config.txt`](scripts/SW-B_config.txt)

## Concepts used

### VPN

A VPN, or virtual private network, allows a device or network to communicate securely over an intermediate network. In this lab, the VPN protects the communication between the Windows client and the internal LAN located behind the FortiGate.

### VPN Client-To-Site

A Client-To-Site VPN connects an individual client to a private network. Unlike a Site-to-Site VPN, here two routers or two complete sites are not connected, but rather a remote device that needs to access an internal network.

Remote client

```text
Windows Server with FortiClient
```

And the protected network is:

```text
LAN B: 192.168.45.0/24
```

### IPSec

IPSec protects IP traffic through encryption, authentication and integrity. In this lab, IPSec is responsible for protecting the traffic that travels between the VPN client and the FortiGate.

### IKEv2

IKEv2 is the protocol that negotiates the security of the tunnel. It defines how the endpoints authenticate, what algorithms are used and how security associations are created.

### Mode Config

Mode Config allows the FortiGate to automatically assign a virtual IP address to the VPN client. That is why the Windows Server receives the address `10.25.84.10` when connecting.

### Separate VPN pool from the LAN

The VPN client does not have to use an IP from the same range of PC-B. In this design, the client receives an IP from the pool `10.25.84.10-10.25.84.100`, while PC-B is in `192.168.45.0/24`. The FortiGate routes the traffic between both segments.

## IP addressing

| Device | Interface / Adapter | IP address | Function |
|---|---|---:|---|
| Windows Server | Lab NIC | 20.25.45.10/24 | Remote client before establishing the VPN |
| Windows Server | FortiClient Adapter | 10.25.84.10/32 | Virtual IP assigned by the FortiGate |
| ISP | Gi0/0 | 20.25.45.1/24 | LAN A gateway / client side |
| ISP | Gi0/1 | 20.25.8.45/30 | Link to FortiGate |
| FortiGate | port1 / WAN_HACIA_ISP | 20.25.8.46/30 | WAN that receives the VPN |
| FortiGate | port2 / GUI | 192.168.68.250/22 | Administration / auxiliary output |
| FortiGate | port3 / LAN_B_INTERNA | 192.168.45.1/24 | LAN B Gateway |
| PC-B | e0 | 192.168.45.10/24 | Internal equipment of LAN B |

## VPN Parameters

| Parameter | Value |
|---|---|
| Type of VPN | IPSec Client-To-Site |
| Client | FortiClient VPN |
| Client equipment | Windows Server |
| Remote gateway | 20.25.8.46 |
| FortiGate WAN Interface | WAN_HACIA_ISP (port1) |
| IKE Version | IKEv2 |
| IP Assignment | Mode Config |
| Authentication | Pre-Shared Key |
| EAP / User | Disabled |
| VPN Pool | 10.25.84.10 - 10.25.84.100 |
| Allowed Internal Network | 192.168.45.0/24 |
| Phase 1 | DES / SHA1 / DH14 |
| Phase 2 | DES / SHA1 / PFS Disabled |
| NAT Traversal | Enabled |
| Firewall Policies | C2S_TO_LANB and LANB_TO_C2S |
| NAT in policies | Disabled |

> Note: DES/SHA1 was retained for laboratory compatibility. In a production environment, it is recommended to use modern algorithms such as AES and SHA-256.

## Configuration

### Configuration of SW-A

SW-A connects the Windows client to the ISP. It was configured as an access switch to keep the client side in a local VLAN.

```cisco
hostname SW-A
no ip domain-lookup

vlan 10
 name LAN_A_CLIENTE_VPN

interface gigabitEthernet0/1
 description To Windows Server Client VPN
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
 no shutdown

interface gigabitEthernet0/0
 description To ISP Gi0/0
 switchport mode access
 switchport access vlan 10
 no shutdown
```

The `Gi0/1` interface connects to the Windows Server and the `Gi0/0` interface connects to the ISP.

### Configuration of SW-B

SW-B connects the FortiGate to PC-B. VLAN 20 was configured for the internal LAN.

```cisco
hostname SW-B
no ip domain-lookup

vlan 20
 name LAN_B_INTERNA

interface gigabitEthernet0/0
 description To FortiGate port3 LAN
 switchport mode access
 switchport access vlan 20
 no shutdown

interface gigabitEthernet0/1
 description To PC-B internal LAN
 switchport mode access
 switchport access vlan 20
 spanning-tree portfast
 no shutdown
```

The `Gi0/0` interface connects to FortiGate `port3` and the `Gi0/1` interface connects to PC-B.

### Configuration of the ISP

The ISP simulates the intermediate network. It does not participate in the VPN; it only routes between the client and the FortiGate WAN.

```cisco
hostname ISP
no ip domain-lookup
ip routing

interface gigabitEthernet0/0
 description To SW-A / Client VPN
 ip address 20.25.45.1 255.255.255.0
 no shutdown

interface gigabitEthernet0/1
 description To FortiGate port1
 ip address 20.25.8.45 255.255.255.252
 no shutdown
```

### Interface Configuration on FortiGate

In the FortiGate GUI, the main interfaces were validated:

- `WAN_HACIA_ISP (port1)` with IP `20.25.8.46/30`.
- `LAN_B_INTERNA (port3)` with IP `192.168.45.1/24`.
- `GUI (port2)` with IP `192.168.68.250/22` for administration.

![FortiGate Interfaces](images/02_fortigate_interfaces.png)

### Static Route Configuration

Two main routes were configured:

- Default route to `192.168.68.1` via `GUI (port2)`.
- Route to `20.25.45.0/24` via `20.25.8.45` by `WAN_HACIA_ISP (port1)`.

![FortiGate Static Routes](images/03_fortigate_static_routes.png)

The route to `20.25.45.0/24` allows the FortiGate to respond to the Windows client located on the ISP side.

### Address Object Configuration

Objects were created to identify the networks used by the policies:

- `C2S_RANGE`: VPN client pool `10.25.84.10-10.25.84.100`.
- `LAN_B_INTERNA`: internal network `192.168.45.0/24`.

![Address Objects](images/05_fortigate_addresses.png)

### VPN Tunnel Configuration

The `C2S_IKE` tunnel appears in `VPN > VPN Tunnels` within the Dialup FortiClient group. It is associated with the interface `WAN_HACIA_ISP (port1)` and shows an active dialup connection when the FortiClient connects.

![VPN Tunnel](images/06_fortigate_vpn_tunnel.png)

### Firewall Policy Configuration

Two policies were configured:

| Policy | Source | Destination | Function |
|---|---|---|---|
| C2S_TO_LANB | C2S_IKE / C2S_RANGE | port3 / LAN_B_INTERNA | Allows client VPN access to LAN B |
| LANB_TO_C2S | port3 / LAN_B_INTERNA | C2S_IKE / C2S_RANGE | Allows response and testing from LAN B to the client VPN |

![Firewall policies](images/04_fortigate_firewall_policies.png)

Both policies have `ACCEPT`, service `ALL`, schedule `always` and NAT disabled.

### FortiClient Configuration

Before connecting, FortiClient displays the VPN `C2S_IKE` ready to initiate the connection.

![FortiClient before connecting](images/07_forticlient_antes_de_conectar.png)

When connecting, FortiClient displays status `VPN Connected` and assigns the IP `10.25.84.10` to the client.

![FortiClient connected](images/08_forticlient_conectado.png)

## Packet flow

The general operation of the VPN is as follows:

1. The Windows Server has initial connectivity to the FortiGate via the ISP.
2. FortiClient initiates an IPSec IKEv2 VPN to `20.25.8.46`.
3. The FortiGate receives the connection at `WAN_HACIA_ISP (port1)`.
4. IKEv2 negotiates the Phase 1 and Phase 2 of the tunnel.
5. Mode Config assigns the client the IP `10.25.84.10`.
6. The policy `C2S_TO_LANB` allows the client VPN to access `192.168.45.0/24`.
7. The policy `LANB_TO_C2S` allows reverse communication from PC-B to the client VPN.
8. Traffic crosses protected by IPSec between FortiClient and FortiGate.

## Connectivity tests

### Ping from Windows to PC-B

![Windows Ping to PC-B](images/09_ping_windows_a_pc_b.png)

The ping to `192.168.45.10` responds with 0% loss, validating access from the client VPN to LAN B.

### IPConfig in Windows

![Windows IPConfig](images/10_ipconfig_windows.png)

The VPN IP `10.25.84.10`, the management IP `192.168.68.249`, and the lab IP `20.25.45.10` are observed.

### Tracert from Windows to PC-B

![Tracert Windows to PC-B](images/11_tracert_windows_a_pc_b.png)

The `tracert` to `192.168.45.10` shows the first hop to FortiGate `20.25.8.46` and then the final destination.

### Ping from PC-B to the VPN client

![Ping PC-B to the VPN client](images/13_ping_pc_b_a_cliente_vpn.png)

PC-B is able to ping `10.25.84.10`, confirming reverse communication towards the VPN client.

### Trace from PC-B to the VPN client

![Trace PC-B to the VPN client](images/14_trace_pc_b_a_cliente_vpn.png)

The trace shows the first hop to FortiGate `192.168.45.1` and then arrival at `10.25.84.10`. The message `ICMP type:3, code:3, Destination port unreachable` is expected in UDP-based traceroute and confirms that the destination responded.

## Verification commands

On Windows Server:

```cmd
ipconfig
ping 192.168.45.10
tracert 192.168.45.10
```

On PC-B

```text
ping 10.25.84.10
trace 10.25.84.10
```

On FortiGate GUI:

```text
Network > Interfaces
Network > Static Routes
Policy & Objects > Firewall Policy
Policy & Objects > Addresses
VPN > VPN Tunnels
```

## Expected result

FortiClient should display the connection status and the virtual address assigned to the session. The address below belongs to this lab session.

```text
VPN Connected
```

```text
10.25.84.10
```

Verify successful replies from Windows to PC-B and from PC-B to the VPN client.

## Result

FortiClient displayed `VPN Connected` for the client at `10.25.84.10`. The FortiGate tunnel `C2S_IKE` was active. The Windows host and PC-B both returned replies.

### Trace the path from Windows

Record the virtual address shown in FortiClient and check which interface Windows selects for the PC-B network. If the tunnel is up but the host never replies, look for a FortiGate session sourced from that virtual address. If the request reached PC-B, check its return route to the client address pool.

---

iClexi · [MIT License](LICENSE)
