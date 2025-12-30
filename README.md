## Context
This scenario builds on the basic small office network by introducing **network segmentation and firewall-style access control** using a dedicated router.

The goal is to separate user devices from server infrastructure and control traffic flow between networks.

---

## Network Overview

- Small office environment
- 2 routers:
  - ISP Router (upstream gateway)
  - Firewall Router (internal security control)
- 1 Layer 2 switch
- 1 Server (DHCP + services)
- 4 Client PCs

---

## Network Topology

### Subnets

| Network Purpose | Subnet | Gateway |
|----------------|--------|---------|
| Users LAN | 192.168.20.0/24 | 192.168.20.1 |
| Server Network | 192.168.30.0/24 | 192.168.30.1 |
| Router Interconnect | 192.168.10.0/24 | 192.168.10.254 |

---

## Device IP Configuration

### Firewall Router
- LAN Interface: `192.168.20.1 /24`
- Server Interface: `192.168.30.1 /24`
- Uplink Interface: `192.168.10.254 /24`

### Server
- IP Address: `192.168.30.2`
- Subnet Mask: `255.255.255.0`
- Default Gateway: `192.168.30.1`
- DHCP Service: Enabled

### DHCP Configuration
- Pool Network: `192.168.20.0 /24`
- Default Gateway: `192.168.20.1`
- Clients receive IP addresses dynamically

---

## Routing

Static routing is configured so that:
- Users can reach the server network
- Traffic passes through the firewall router
- Networks are isolated by default

---

## Firewall Rules (ACLs)

### ICMP Restriction
- Clients **cannot ping** the firewall router interface
- Improves security by hiding infrastructure devices

### Allowed Services to Server
- HTTP (TCP 80)
- HTTPS (TCP 443)

### Denied Traffic
- All other traffic to the server is blocked

This simulates a real-world firewall policy where only required services are exposed.

---

## Verification & Testing

- DHCP successfully assigns IP addresses to clients
- Clients can access the server on ports **80 and 443**
- ICMP to firewall router is blocked
- Simulation Mode confirms ACL enforcement

---

## Security Observations

- Network segmentation reduces attack surface
- Firewall rules enforce least-privilege access
- Infrastructure devices are protected from direct user access
- This design reflects real enterprise and ISP environments

---

## Result

- Functional segmented network
- Controlled access between users and server
- Improved security posture compared to flat network design

---

## Lab Implementation

- Tool: Cisco Packet Tracer
- Devices:
  - 2x Cisco 2911 Routers
  - 1x Cisco 2960 Switch
  - 1x Server
  - 4x Client PCs

---

## Next Improvements

- VLAN separation
- Stateful firewall (ASA)
- IDS/IPS simulation
- Logging and monitoring
