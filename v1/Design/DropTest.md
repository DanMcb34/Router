# Drop Test
## Description
This is the L3 IP header check that will occur right after the whole batch has been collected (RFC 1812 (Requirements for IP Version 4 Routers, Section 5.2.2)). This assigns each packet with a GOODIPSTATE or BADIPSTATE, from now on the further filters and checks will check this state first before performing anything on it. 

---
```mermaid
flowchart TD
    Start[["DropTest(byte[])<br/>return byte[]"]] --> C1{"Check l3 len<br/>with l2 header"}
    
    C1 -- yes --> C2{"Check<br/>checksum"}
    C1 -- no --> Bad["return BADIPSTATE"]
    
    C2 -- yes --> C3{"check its ipv4"}
    C2 -- no --> Bad
    
    C3 -- yes --> C4{"Check its<br/>bigger than<br/>min len"}
    C3 -- no --> Bad
    
    C4 -- yes --> C5{"Check ip<br/>header len is<br/>equal to ip len"}
    C4 -- no --> Bad
    
    C5 -- yes --> Good["return GOODIPSTATE"]
    C5 -- no --> Bad
```
---
>[!] Very VERY basic if statement. Ideally I will find some way of making this more mathematical. But as this is the design phase its difficult to know. When I actually see a batch of packets I should be able to decipher which of these checks can be done with simple equations and which need full on if statements.
