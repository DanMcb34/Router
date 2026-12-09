# Create NAT index
## Description
This creates the index for the NAT hash table. The hashing algorithm went through multiple changes before finding a hashing algorithm which fast, unique, commutative and shuffled the different inputs properly. The main issue is that IPs tend to be very clustered. I wanted to maximise my entropy distribution and make my hashes have a avalanche effect if a single bit was changed.

### Hashing Versions

| Attempt | Formula | Sequence ($\text{len}=8$) | Outcome & Flaw |
| :--- | :--- | :--- | :--- |
| **1. Exponential Midpoint** | $\left(\frac{\text{len}}{2}\right)^n \text{ AND } \text{len}$ | `0, 0, 0...` | Higher powers of $4$ shift all bits out of range, collapsing every probe to `0`. |
| **2. Midpoint XOR Linear** | $\left(\frac{\text{len}}{2}\right) \oplus n$ | `4, 5, 6, 7, 0, 1, 2` | Covers all slots, but is very linear. Will cluster a lot. |
| **3. Midpoint XOR Power** | $\left(\frac{\text{len}}{2}\right) \oplus n^{n+1}$ | `4, 5, 4, 5...` | Non-linear jump, but immediately repeats duplicates when wrapped to table size. |
| **4. Prime-Weighted XOR** | $\left(\frac{\text{len}}{2}\right) \oplus 7(n^{n+1})$ | `3, 0, 1, 2, 7, 4, 5, 6` | This jumps around perfectly and fills the list entirely. But is seriously heavy on CPU |
| **5. Final (`v1`): Prime Circular Rotate** | $\operatorname{ROTL}(\text{CollisionN} \times P_{\text{large}}, n+1) \land \text{len}$ | Uniform non-linear scatter | **Implemented:** Circular bit rotation preserves all entropy bits and is light work for the CPU. |

---
```mermaid
flowchart TD
    Start[["CreateNatIndex(sip, dip, spt, dpt, udp, hash)"]] --> Proto["<b>// Make protocol 10 for TCP and 1 for UDP</b><br/>protocol = 10 - (9 * udp)<br/><i>// udp is 1 if true and 0 if false</i>"]
    
    Proto --> Hash["uniqueNat = ((sip &lt;&lt; 4) ^ dip) ^ ((spt &lt;&lt; 4) ^ dpt) &lt;&lt; protocol<br/><i>// IP XOR, then port XOR, then XOR each, then left shift by protocol</i><br/>hashindex = uniqueNat &amp; hash.tablelen"]
    
    Hash --> Return(["return index"])
```
---
