### &#x20;**Basic Switch Configuration and Network Connectivity Using Cisco Packet Tracer**





&#x20;1. **Project Overview**



This project demonstrates basic switch configuration and network connectivity using Cisco Packet Tracer.



The practical involved configuring two Cisco 2960 switches, connecting four PCs, assigning IP addresses, and testing communication between the computers.



&#x20;2. Objectives



\- Configure the hostname of each switch.

\- Set the enable password and enable secret.

\- Configure the console password.

\- Connect two switches and four PCs.

\- Assign IP addresses to the PCs.

\- Test network connectivity using the ping command.



&#x20;3. **Tools and Equipment**



\- Cisco Packet Tracer

\- 2 Cisco 2960 switches

\- 4 PCs

\- Copper Straight-Through cables

\- Copper Cross-Over cable



&#x20;4. **Network Topology**



The network consists of two switches connected to each other, with two PCs connected to each switch.



5\. **IP Address Configuration**



| Device | IP Address | Subnet Mask |

|---|---|---|

| PC0 | 192.168.1.1 | 255.255.255.0 |

| PC1 | 192.168.1.2 | 255.255.255.0 |

| PC2 | 192.168.1.3 | 255.255.255.0 |

| PC3 | 192.168.1.4 | 255.255.255.0 |



&#x20;**6. Switch Configuration**



The following configurations were performed on both switches. 



enable

configure terminal

hostname SW1

enable password cisco

enable secret class

line console 0

password cisco

login

exit





The hostname was changed to SW2 when configuring the second switch.



**Note**:These passwords were used for this learning lab only, not for production networks.



&#x20;**7. Connectivity Testing**



The ping command was used to test communication between the four PCs.



The computers were tested against one another to confirm that they could communicate over the network.



&#x20;**8. Results**



The practical was completed successfully. The four PCs were able to communicate with one another through the two configured switches.



**9. What I Learned**



Through this practical, I gained experience in:



\- Basic Cisco IOS commands.

\- Switch hostname configuration.

\- Password configuration.

\- Connecting network devices.

\- Assigning IPv4 addresses.

\- Testing network connectivity using ping.



**10. Project Files**



* Basic-Switch-Configuration.pkt – Packet Tracer project file.
* Screenshots: Screenshots showing practical evidence.



&#x20;**11. Conclusion**



This project helped me understand the fundamentals of switch configuration and basic network connectivity using Cisco Packet Tracer.



It is one of my foundational networking projects as I continue learning cybersecurity and network security.

