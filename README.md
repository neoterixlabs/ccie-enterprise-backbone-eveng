# Neoterix Labs: The Living Enterprise Backbone (EVE-NG)

![Multi-Region Enterprise Backbone](assets/master-topology.png)

A 51-phase progressive EVE-NG network architecture project built from basic Layer-2 campus switching up to multi-AS BGP, MPLS VPNv4, IPsec DMVPN Phase 3, dual-stack IPv6, and PIM multicast.

Instead of disconnected 3-router lab exercises, every phase builds directly on top of the previous topology across one continuous 39-node enterprise and service provider network.

- **Website & Interactive Labs:** https://neoterixlabs.com
- **Full 51-Phase Syllabus & Workbook:** https://neoterixlabs.com/store
- **Free Lab Archive:** https://neoterixlabs.com/labs

---

## Free Files in This Repository

You can download and test these files on your own EVE-NG setup before deciding on the full workbook:

1. **[12-Page Sample Workbook PDF](samples/Neoterix_Labs_Sample_Preview.pdf)** - Includes the full 51-phase table of contents, EVE-NG setup guide, hardware sizing, and complete Phase 01 walkthrough with Cisco CLI outputs.
2. **[Sample Empty EVE-NG Topology (.UNL)](samples/Neoterix_Labs_Sample_Empty_Topology.unl)** - Test file to verify that the canvas imports cleanly into your EVE-NG Community or Pro installation.
3. **[Live CLI Verification Captures](cli-proofs/)** - Real Cisco IOS CLI outputs captured from the running EVE-NG lab:
   - [Phase 01 Vancouver Switching CLI Proofs (TXT)](cli-proofs/phase01-vancouver-switching-cli-proofs.txt)
   - [Phase 38 DMVPN Phase 3 & AES-256 IPsec CLI Proofs (TXT)](cli-proofs/phase38-dmvpn-ipsec-cli-proofs.txt)

---

## Architecture Overview (8 Regions & Multiple Autonomous Systems)

The network connects 8 enterprise regions through Global Service Providers (GSP1-3, AS 50001-50003), Regional Service Providers (RSP1-3, AS 60001-60003), and an Internet Edge (AS 90000):

- **North America:** Vancouver (VAN), Toronto (TOR), Calgary Policy Hub (YYC), Seattle (SEA), Chicago (ORD), Montreal (YUL)
- **Asia-Pacific:** Tokyo (TYO), Singapore (SIN)

---

## 51-Phase Progression

| Stage | Phases | Core Technologies Covered |
| :--- | :--- | :--- |
| **1. Foundation** | Phases 01-12 | 802.1Q Trunks, VTP (Server/Client/Transparent/Off), Rapid-PVST+, SVIs, /32 Loopbacks, /30 & /29 Subnets |
| **2. Enterprise Routing & VRFs** | Phases 13-25 | Multi-VRF Isolation (5 VRFs), PPP-CHAP Serial Links, Dual-Stack IPv6, Multi-Area OSPFv2, Classic EIGRP MD5 |
| **3. Advanced Backbone & VPNs** | Phases 26-41 | iBGP Route Reflection, BGP-Free Core, eBGP Peering, Redistribution, DMVPN Phase 3, AES-256 IPsec, MPLS LDP, MP-BGP VPNv4 |
| **4. Filtering, NAT, IPv6 & Hardening** | Phases 42-51 | Outbound Prefix-List Filtering (`ALL_SP`), Centralized PAT & Troubleshooting, BGP Weight 100, OSPFv3, MP-BGP IPv6, PIM-SM Multicast, Port-Security, SSHv2, NetFlow, Auth NTPv6 |

---

## EVE-NG Hardware & Cisco Image Requirements

- **EVE-NG Edition:** Community Edition or Pro (VMware Workstation Pro, ESXi, or bare-metal Linux)
- **RAM:** 16 GB minimum (for single-region phases); 24-32 GB recommended to run all 39 nodes simultaneously
- **CPU:** 4-8 vCPUs with Intel VT-x/EPT or AMD-V enabled
- **Cisco Images:** Tested with lightweight Cisco IOL L2/L3 and vIOS/vIOS-L2 images. Proprietary Cisco IOS images are not included and must be supplied through valid Cisco licensing (such as Cisco Modeling Labs Personal or CCO).

---

## Editions Available on Neoterix Labs

- **Digital PDF Edition ($149):** Complete 350+ page manual covering all 51 phases with CLI configurations and verification outputs.
- **Pro PDF + Web Portal ($249):** Master PDF plus lifetime access to the searchable interactive web portal.
- **Complete EVE-NG Kit ($349):** Master PDF + Web Portal + ready-to-import 39-node `.UNL` topology with pre-loaded startup and verified final configurations.

Questions or academic/team inquiries: `info@neoterixlabs.com`
