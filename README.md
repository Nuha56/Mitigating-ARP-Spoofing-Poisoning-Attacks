# 🛡️ Mitigating ARP Spoofing & Poisoning Attacks

🚀 **Thrilled to share my latest hands-on networking project!** 💻🛡️

I have successfully designed and implemented a complete secure local network infrastructure from scratch using Cisco Packet Tracer. What makes this project special to me is that it was entirely independently developed as an unguided lab!

### Key highlights of the configuration:
🔹 Configured basic routing and validated interface states on the gateway.
🔹 Implemented **Dynamic ARP Inspection (DAI)** on the core switch to enforce Layer 2 security.
🔹 Built comprehensive security configurations utilizing explicit **Trusted Ports** to protect end-devices.

---

### 📥 Project Source File
You can download the completed Cisco Packet Tracer lab file to test and explore the topology directly:
👉 **[Download Packet Tracer Lab File (.pkt)](Mitigating-ARP-Spoofing-Poisoning-Attacks.pkt)**

---

### 🔍 Real-World Troubleshooting Experience:
During the verification phase, I simulated an interesting Layer 2 security vulnerability where an attacker tried to poison the local network using **ARP Spoofing**. Upon troubleshooting, I verified that unauthorized, malicious ARP replies are now automatically dropped by the switch—achieving 100% successful end-to-end communication with 0% packet loss!

---

## 🛠️ Implementation Documentation

### 1. Network Topology
Here is the design of the network showcasing the secure connection between the College-Router, Core-Switch, and the host devices:

![Network Topology](images/topology.png)

---

### 2. Router Basic Configuration & Verification
Validating that the gateway interfaces are up and running perfectly:

![Router CLI Verification](images/router-cli.png)

---

### 3. Switch DAI Security Hardening
Enabling Dynamic ARP Inspection and setting up the trust hierarchy on the Core-Switch:

![Switch Security Configuration](images/switch-cli.png)

---

### 4. Secure ARP Table Verification
The end-host successfully and securely mapping the legitimate MAC address of the default gateway:

![PC ARP Table Verification](images/pc-arp.png)

---

Special thanks to @Cisco and @Midocean University for inspiring practical engineering skills.

Feedback is always welcome!

_Configured independently by Nuha._
