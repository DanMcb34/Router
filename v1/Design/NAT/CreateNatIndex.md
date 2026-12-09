# Create NAT index
## Description
This creates the index for the NAT hash table. Very simple and lightweight for the CPU. It does not check if the space is taken it just creates the index number for use later.

---
```mermaid
flowchart TD
    Start[["CreateNatIndex(sip, dip, spt, dpt, udp, hash)"]] --> Proto["<b>// Make protocol 10 for TCP and 1 for UDP</b><br/>protocol = 10 - (9 * udp)<br/><i>// udp is 1 if true and 0 if false</i>"]
    
    Proto --> Hash["uniqueNat = ((sip &lt;&lt; 4) ^ dip) ^ ((spt &lt;&lt; 4) ^ dpt) &lt;&lt; protocol<br/><i>// IP XOR, then port XOR, then XOR each, then left shift by protocol</i><br/>hashindex = uniqueNat &amp; hash.tablelen"]
    
    Hash --> Return(["return index"])
```
---

>[!NOTE]
>I shift the source IP and the port by 4 and then XOR then with each the destination IP and the destination PORT (creating a XOR IP and a XOR Port) then I XOR the IP and the Port and finally shift the whole thing by the protocol. The protocol either 1 or 10. This is done by using the equation 10 - (9 * udp). If the packet is UDP then the variable "udp" will be 1 and so the equation will result in 10 - 9 = 1. If the packet is TCP then "udp" will be 0 and so the equation will be 10 - 0 = 10.
