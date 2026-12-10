# 🛡️ Project: MITM Attack via ARP Spoofing on a Local Network

## 📌 Description
This project demonstrates the vulnerability of the ARP (Address Resolution Protocol) on a local network. It simulates a **Man-in-the-Middle (MITM)** attack to intercept a victim's traffic and proves that unencrypted protocols (FTP, HTTP) expose credentials in plaintext.

## 🎯 Objectives
- Understand the structural flaw of ARP.
- Perform ARP poisoning using **Bettercap** and **Ettercap**.
- Analyze traffic with **Wireshark** and **tcpdump**.
- Propose countermeasures (SFTP/HTTPS encryption, DAI).

## 🖥️ Technical Environment
| Machine | Role | IP | Tools |
| :--- | :--- | :--- | :--- |
| **Ubuntu** | Victim | 10.0.2.10 | Apache, vsftpd |
| **Debian** | Gateway | 10.0.2.1 | NAT Routing |
| **Kali** | Attacker | 10.0.2.66 | Bettercap, Ettercap, Wireshark |

## 📂 Repository Contents
- `/report/` : Complete project report (PDF).
- `/presentation/` : Presentation slides (PPTX/PDF).
- `/screenshots/` : Evidence screenshots (ARP, FTP, HTTP, HTTPS).
- `README.md` : This file.

## 🚀 Reproducing the Lab
1. Create 3 VMs on VirtualBox (Host-Only network `10.0.2.0/24`).
2. Configure static IPs (see report).
3. Launch the attack with Ettercap/Bettercap on Kali.
4. Capture traffic with tcpdump or Wireshark.

## 🛡️ Countermeasures
- Protocol encryption (SFTP, HTTPS).
- Dynamic ARP Inspection (DAI) on the switch.
- Detection with Arpwatch or Snort.

## 👩‍🎓 Author
**Lyna BENTARZI** - M2 Cyber Security, Higher Institute of Sciences, Algiers.
