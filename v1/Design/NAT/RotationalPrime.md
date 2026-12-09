# Rotational Prime
## Description
This is the hash collision avoidance algorithm. The hashing algorithm went through multiple changes before finding a hashing algorithm which fast, unique, commutative and shuffled the different inputs properly. The main issue is that IPs tend to be very clustered. I wanted to maximise my entropy distribution and make my hashes have a avalanche effect if a single bit was changed.

### Hashing Versions

| Attempt | Formula | Sequence ($\text{len}=8$) | Outcome & Flaw |
| :--- | :--- | :--- | :--- |
| **1. Exponential Midpoint** | $\left(\frac{\text{len}}{2}\right)^n \text{ AND } \text{len}$ | `0, 0, 0...` | Higher powers of $4$ shift all bits out of range, collapsing every probe to `0`. |
| **2. Midpoint XOR Linear** | $\left(\frac{\text{len}}{2}\right) \oplus n$ | `4, 5, 6, 7, 0, 1, 2` | Covers all slots, but is very linear. Will cluster a lot. |
| **3. Midpoint XOR Power** | $\left(\frac{\text{len}}{2}\right) \oplus n^{n+1}$ | `4, 5, 4, 5...` | Non-linear jump, but immediately repeats duplicates when wrapped to table size. |
| **4. Prime-Weighted XOR** | $\left(\frac{\text{len}}{2}\right) \oplus 7(n^{n+1})$ | `3, 0, 1, 2, 7, 4, 5, 6` | This jumps around perfectly and fills the list entirely. But is seriously heavy on CPU |
| **5. Final (`v1`): Prime Circular Rotate** | $\mathrm{ROTL}(\text{CollisionN} \times P_{large}, n+1) \land \text{len}$ | Uniform non-linear scatter | **Implemented:** Circular bit rotation preserves all entropy bits and is light work for the CPU. |
---
```mermaid
flowchart TD
    Start[["RotationalPrime(index, CollisionN, hash)"]] --> Calc["index = binary_rotate(CollisionN * BIGPRIME, index + 1) &amp; hash.tablelen"]
    Calc --> Return(["return index"])
```
