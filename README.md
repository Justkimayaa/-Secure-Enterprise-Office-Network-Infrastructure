# Secure Campus Network Infrastructure

### Enterprise Network Design and Implementation using Cisco Packet Tracer

## 📌 Project Overview

Designed and implemented a secure and scalable campus network infrastructure using Cisco Packet Tracer to establish communication between different departments and centralized application servers.

The network follows a hierarchical architecture with multilayer switching, VLAN segmentation, inter-VLAN routing, and dynamic routing using OSPF. Network security is implemented through Standard and Extended Access Control Lists (ACLs), along with SSH for secure remote device management.

The project simulates a real-world campus environment with separate Manager and User departments and application servers representing WhatsApp, Google, Instagram, and Facebook.

## 🎯 Project Objectives

- Design a structured campus network infrastructure.
- Establish communication between Manager and User departments.
- Implement network segmentation using VLANs.
- Enable communication between different networks using routing.
- Configure secure access using ACLs and SSH.
- Simulate application server connectivity.
- Improve network reliability through STP and EtherChannel.

## 🏗️ Network Architecture

The network consists of the following components:

### 1. Switching Infrastructure
- Multilayer switch for Layer 3 switching and inter-VLAN routing.
- Access switches for connecting end-user devices.
- 802.1Q trunking for carrying multiple VLANs.
- EtherChannel using LACP for link aggregation.
- Spanning Tree Protocol (STP) for loop prevention.

### 2. VLAN Configuration

| VLAN ID | Department | Network |
|---|---|---|
| 50 | User | 192.168.50.0/24 |
| 70 | Manager | 192.168.70.0/24 |

**Configured SVI Addresses:**

- VLAN 50: 192.168.50.1
- VLAN 70: 192.168.70.1

### 3. Routing Infrastructure

- Configured multiple Cisco 2811 routers.
- Implemented OSPF dynamic routing for communication between different networks.
- Configured Layer 3 connectivity between the multilayer switch and routers.
- Verified network reachability using ICMP ping.

### 4. Application Server Configuration

Integrated application servers to simulate real-world internet and application services.

| Server | IP Address | Simulated Service |
|---|---|---|
| WhatsApp | 7.7.7.2 | Messaging |
| Google | 7.7.7.3 | Search |
| Instagram | 8.8.8.2 | Social Media |
| Facebook | 8.8.8.3 | Social Media |

### 5. Network Security

**Standard ACL**
- Configured Standard ACL to control traffic based on source IP addresses.
- Restricted access from selected network segments.

**Extended ACL**
- Implemented Extended ACL to control traffic using source and destination information.
- Applied traffic filtering to improve network security.

**SSH Configuration**
- Enabled SSH for secure remote access to network devices.
- Configured encrypted remote device management.

## ⚙️ Technologies and Protocols Used

| Technology | Purpose |
|---|---|
| Cisco Packet Tracer | Network simulation |
| VLAN | Network segmentation |
| SVI | Inter-VLAN routing |
| 802.1Q | VLAN trunking |
| STP | Loop prevention |
| EtherChannel (LACP) | Link aggregation |
| DHCP | Automatic IP allocation |
| OSPF | Dynamic routing |
| Standard ACL | Source-based traffic filtering |
| Extended ACL | Detailed traffic filtering |
| SSH | Secure remote management |
| ICMP | Network connectivity testing |

## 🧪 Testing and Verification

The following commands were used for network configuration and troubleshooting:

```bash
show vlan brief
show interfaces trunk
show etherchannel summary
show spanning-tree
show ip interface brief
show ip route
show ip ospf neighbor
show access-lists
show ip ssh
```

Connectivity testing:

```bash
ping 192.168.50.1
ping 192.168.70.1
ping 7.7.7.2
ping 7.7.7.3
ping 8.8.8.2
ping 8.8.8.3
```

## 🛠️ Tools Required

- Cisco Packet Tracer
- Windows / Linux operating system
- Basic knowledge of CCNA networking concepts

## 🚀 How to Run the Project

1. Download or clone this GitHub repository.
2. Install Cisco Packet Tracer.
3. Open the `.pkt` project file.
4. Explore the network topology and device configurations.
5. Test connectivity between departments and application servers.
6. Verify routing and security configurations.

## 📂 Project Structure

```text
Secure-Campus-Network/
│
├── README.md
│
├── Secure-Campus-Network.pkt
│
└── Screenshots/
    └── campus-network-topology.png
```

## 📚 Key Learning Outcomes

- Practical implementation of VLANs and inter-VLAN routing.
- Understanding enterprise routing and switching.
- Configuring OSPF dynamic routing.
- Implementing network security using ACLs.
- Configuring SSH for secure device administration.
- Troubleshooting network connectivity.
- Understanding enterprise campus network architecture.

## 👩‍💻 Author

**Kanchan Patil**

GitHub: https://github.com/Justkimayaa

LinkedIn: https://linkedin.com/in/kanchan-patil

---

*This project was developed as part of practical CCNA networking learning using Cisco Packet Tracer.*

