# V1 Description

### Introduction
This was my first ever attempt in making a router so I fully expected to make loads of errors, issues and get loads of headaches. However, turns out I actually really enjoyed focusing on specific bits and understanding what the CPU preferred. Discovering what allowed for the best performance really changed how I code. Comparing my previous project (DHCP) I can already see how much I've changed. I can barely look through my DHCP code without feeling ill. My favourite part was using batch processing. This changed my thinking from, creating a filter machine to creating a factory. I reduced the if statements as much as possible and preferred using maths rather than if blocks. It was tough! The hardest part was trying to figure out what is actually more efficient. I refrained from using research as much as possible and instead tried using what I've learned from studying for Network+.

## Modules

### Main()
[Flowchart](./Design/Main.md)
**Logic:** This collects raw frames in batches of 64 packets (unless it times out). Then it will pass the entire batch through 1 function at a time. Starting with the header validation. This is done as to ensure 1. The packet is safe to be processed and 2. the packet is RFC compliant (RFC 1812). Route resolution follows, which uses a Longest Prefix Match by walking through a 32 bit binary prefix trie until a Network ID has been found. Also ensuring that its the most detailed NID by continuing to walk until the trie ends.
 
