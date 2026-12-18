# SNMP Synthesis – Lab 5 · Group 28
 
**Authors:** Daniel GUIMARAES · Emiliens HENSKENS · **Written on:** 07/12/2026
 
Back to the [infrastructure documentation](https://github.com/danigmrs/Admin3group28/wiki/Lab-5-SNMP-Monitoring-(English)).
 
---
 
## 1. OID and MIB
 
All the information of an SNMP device is stored in a big tree, the same for every device. An OID is the numeric address of a piece of information in that tree. For example, `1.3.6.1.2.1.1.5.0` is the name of the machine, and the ".0" at the end means there is only one value.
 
A MIB is a file that gives readable names to these numbers. Thanks to it, we can write "sysName" instead of a long series of numbers.
 
In our lab, no MIBs were installed on nms2801. So `snmpwalk … system` did not work, but the numeric version worked and returned "hyps2801". Conclusion: the agent only knows the numbers, and the MIB is only there for humans.
 
## 2. The community (v1 and v2c)
 
In v1 and v2c, "security" relies on a community, a kind of shared password. It can be read-only (ro) or read-write (rw).
 
The problem is that it is sent in clear text. In Wireshark, we could directly see "Grp28Com" in packet 1, and the answer "hyps2801" in packet 2. Capturing a single packet is enough to be able to query the device.
 
![Packet 1: community in clear text](images/fig05-wireshark-avant.png)
*Figure 1 – Capture of the 7 SNMP packets. Packet 1 (v2c request) is selected: the community "Grp28Com" appears in clear text in the hexadecimal pane, on the right.*
 
To limit the risk, we used a read-only community, allowed only from LibreNMS (10.28.0.20). At first, this blocked our tests because the VM was still using its old IP address (10.28.0.56). It protects a little, but not completely, because an IP address can be spoofed.
 
## 3. SNMPv3
 
v3 replaces the community with users and passwords (USM). It brings three things:
 
- authentication: each message is signed, so we know who sends it and that it has not been modified;
- encryption: the content is unreadable for others;
- anti-replay: an old message that is copied and sent again is rejected.
 
VACM also makes it possible to choose which parts of the tree each user can see.
 
There are 3 levels: noAuthNoPriv, authNoPriv and authPriv. We chose authPriv (SHA + AES) for the user librenms.
 
In the capture, the manager first asks for the agent's engineID (packets 3 and 4), because the keys are computed from this identifier. Then, in packets 5 and 6, we can see the user name, but the content is encrypted (encryptedPDU). When we give the passwords to Wireshark, everything becomes readable again. This proves that only someone who knows the secrets can read the exchanges.
 
![Before decryption](images/fig05-wireshark-avant.png)
*Figure 2 – Before decryption: packets 5 and 6 only show "encryptedPDU: privKey Unknown".*
 
![After decryption](images/fig06-wireshark-apres.png)
*Figure 3 – After giving the user and its passwords to Wireshark: packets 5 and 6 become readable again (get-request / get-response 1.3.6.1.2.1.1.5.0).*
 
## 4. Traps
 
Normally, the manager queries the agent regularly: this is polling (UDP port 161, every 5 minutes with LibreNMS). With a trap, it is the other way around: the agent notifies the manager itself when an event happens (UDP port 162).
 
A trap is not acknowledged, so it can get lost. That is why the inform exists: the manager must answer, otherwise the agent sends the message again. In practice, both are used: polling for the graphs, traps to be alerted immediately.
 
In the lab, we added `trap2sink 10.28.0.20 Grp28Com` and restarted the service. The agent sent a coldStart trap (packet 7), which means "I have just started". No answer followed, which confirms that a trap is not acknowledged.
 
*Figure 4 – Packet 7: the coldStart trap sent to port 162 (visible on the last line of figures 2 and 3).*
 
---
 
## Bibliography
 
- Harrington, D., Presuhn, R., Wijnen, B. (2002). *RFC 3411 – An Architecture for Describing SNMP Management Frameworks*. IETF. https://www.rfc-editor.org/rfc/rfc3411
- Blumenthal, U., Wijnen, B. (2002). *RFC 3414 – User-based Security Model (USM) for SNMPv3*. IETF. https://www.rfc-editor.org/rfc/rfc3414
- Wijnen, B., Presuhn, R., McCloghrie, K. (2002). *RFC 3415 – View-based Access Control Model (VACM) for SNMP*. IETF. https://www.rfc-editor.org/rfc/rfc3415
- Presuhn, R. (2002). *RFC 3416 – Version 2 of the Protocol Operations for SNMP*. IETF. https://www.rfc-editor.org/rfc/rfc3416
- McCloghrie, K., Rose, M. (1991). *RFC 1213 – Management Information Base for Network Management of TCP/IP-based internets: MIB-II*. IETF. https://www.rfc-editor.org/rfc/rfc1213
- Net-SNMP. *Documentation and manual pages (snmpd.conf, net-snmp-create-v3-user)*. http://www.net-snmp.org/docs/
- LibreNMS. *Install LibreNMS*. https://docs.librenms.org/Installation/Install-LibreNMS/ (accessed on 7 December 2026)
 
## Use of AI
 
The assistant Claude (Anthropic) was used as a guide during the installation of the infrastructure (commands, troubleshooting), to suggest a first structure and a draft of this synthesis, to proofread the final text and to translate it into English. The draft was then entirely reworked and rephrased by the author, and all observations (captures, commands, results) come from our own infrastructure.
 