# 🚀 Enterprise Hybrid WAN Lab  
### DMVPN Phase 3 + MPLS L3VPN (VRF | MP-BGP | IS-IS)

---

## 📌 Overview

This project demonstrates a **real-world enterprise Hybrid WAN architecture** integrating:

- 🔐 **DMVPN Phase 3 (mGRE + IPsec)** over Internet (Primary)
- 🌐 **MPLS Layer 3 VPN (VRF + MP-BGP)** via Service Provider (Secondary)
- 🔁 **Dual-hub redundancy design**
- 🧠 Multi-protocol routing across enterprise and SP domains

The design simulates **secure, scalable, and redundant inter-site connectivity** between multiple enterprise branches.

---

## 🖼️ Network Topology

![Lab Topology](lab.png)

---

## 🧱 Architecture Design

### 🟦 Enterprise Sites

#### 🏢 IBM Network
- DMVPN Phase 3 deployment
- Routing: EIGRP (Overlay)
- Dual Hub Design:
  - 🟢 Primary Hub: IBM-Head-Office
  - 🔵 Secondary Hub: IBM-Main-Office
- Spokes:
  - IBM-Site-1 (192.168.1.0/24)
  - IBM-Site-2 (192.168.2.0/24)

✔ Secure communication over Internet  
✔ Direct spoke-to-spoke tunnels (Phase 3)  

---

#### 🟩 DELL Network
- Routing Protocol: EIGRP 100
- Sites:
  - Site-1 (192.168.1.0/24)
  - Site-2 (192.168.2.0/24)

---

## 🔐 Security (VPN)

- DMVPN secured with **IPsec**
- Encryption ensures confidentiality over Internet
- Dynamic tunnel creation using mGRE + NHRP

---

## 🌐 WAN Connectivity

### 🟢 Primary Path (Internet)
- DMVPN Phase 3
- mGRE tunnels
- NHRP for dynamic spoke-to-spoke communication

---

### 🔵 Secondary Path (Service Provider MPLS)

- MPLS Layer 3 VPN
- VRF-based traffic segmentation
- Backup path for redundancy

---

## 🟨 Service Provider Core

- IGP: **IS-IS**
- MPLS: LDP enabled
- MP-BGP:
  - VPNv4 address-family
  - Route Target import/export

---

## 🧩 VRF Configuration

### IBM VRF
- RD: 1:1
- RT: 100:100

### DELL VRF
- RD: 2:2
- RT: 200:200

✔ Complete customer traffic isolation  
✔ Multi-tenant MPLS design  

---

## 🔁 Routing Design

| Domain | Protocol |
|------|--------|
| DMVPN Overlay | EIGRP |
| IBM CE | RIPv2 |
| DELL CE | EIGRP 100 |
| SP Core | IS-IS |
| MPLS VPN | MP-BGP |

---

## 🔄 Route Redistribution

- RIP ↔ BGP (IBM Sites)
- EIGRP ↔ BGP (DELL Sites)

✔ Enables inter-domain communication  
✔ Ensures route propagation across MPLS  

---

## 🔁 Traffic Flow

1. **Primary Path**
   - DMVPN (Internet)
   - Encrypted (IPsec)

2. **Secondary Path**
   - MPLS L3VPN (SP Cloud)

3. **Failover**
   - Controlled via routing metrics

---

## 🧪 Lab Objectives

- Build scalable Hybrid WAN
- Implement DMVPN Phase 3
- Configure MPLS L3VPN with VRF
- Integrate multiple routing protocols
- Design redundancy (Dual Hub + Dual WAN)

---

## 🚀 Skills Demonstrated

- Advanced Routing & Switching (CCNP/CCIE Level)
- Service Provider Technologies (MPLS, MP-BGP)
- Network Security (IPsec VPN)
- DMVPN Design & Optimization
- Multi-protocol redistribution
- Enterprise WAN architecture design

---

## 📂 Repository Contents

- 📁 EVE-NG Lab File
- 📄 Router Configurations
- 🖼️ Network Diagram

---

## 📌 Future Enhancements

- BGP-based WAN edge (replace RIP/EIGRP)
- DMVPN Phase 3 optimization (QoS)
- Dual ISP Internet simulation
- Automation using Ansible

---

## 👨‍💻 Author

**YASAS SANJAYA**
**Wanna Try import .zip file to eve-ng**
**Router Image: c7200-adventerprisek9-mz.152-4.S6**

---

## ⭐ Summary

This lab showcases a **production-style enterprise WAN design** combining:

✔ Secure Internet VPN (DMVPN + IPsec)  
✔ MPLS L3VPN (Service Provider WAN)  
✔ VRF-based multi-tenant architecture  
✔ Dual-hub redundancy  

---

### 🎯 Aligned with:
- CCNP Enterprise
- CCNP Service Provider
- CCIE Enterprise Infrastructure