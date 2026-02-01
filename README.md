# ARP Poisoning Attack Analysis in a Switched Network Environment

![Cybersecurity](https://img.shields.io/badge/Cybersecurity-1f2937?style=flat&logo=security&logoColor=white)
![Network Security](https://img.shields.io/badge/Network%20Security-0f172a?style=flat)
![ARP Poisoning](https://img.shields.io/badge/ARP%20Poisoning-b91c1c?style=flat)
![MITM](https://img.shields.io/badge/MITM%20Attack-7c2d12?style=flat)
![Packet Analysis](https://img.shields.io/badge/Packet%20Analysis-1d4ed8?style=flat)
![Wireshark](https://img.shields.io/badge/Wireshark-1679c1?style=flat&logo=wireshark&logoColor=white)
![Cisco](https://img.shields.io/badge/Cisco%20Switching-049fd9?style=flat&logo=cisco&logoColor=white)

## Overview
This lab examines the exploitation of the Address Resolution Protocol (ARP) in a switched network environment. The objective was to analyze standard ARP behavior, execute an ARP poisoning attack, and detect indicators of compromise through packet capture analysis and switch-level monitoring.

## Scope of Work
- Analysis of normal ARP request and reply operations  
- Execution of ARP spoofing to impersonate the default gateway  
- Interception and inspection of network traffic during a MITM attack  
- Identification of duplicate IP-to-MAC mappings using Wireshark  
- Correlation of packet-level findings with switch MAC address table entries  

## Tools and Technologies
- Kali Linux (ARP utilities and spoofing tools)  
- Wireshark (protocol and traffic analysis)  
- Cisco Switch (MAC address table inspection)  

## Key Findings
- ARP lacks authentication, making it inherently vulnerable to spoofing  
- ARP poisoning enables traffic interception without immediate user awareness  
- Duplicate IP-to-MAC mappings are reliable indicators of ARP-based attacks  
- Switch MAC address tables provide critical evidence for validating suspicious activity  

## Conclusion
This lab demonstrates how ARP poisoning can compromise traffic integrity in enterprise networks. The findings reinforce the importance of Layer 2 security controls, continuous monitoring, and mitigation mechanisms such as port security and Dynamic ARP Inspection (DAI).
