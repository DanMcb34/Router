```mermaid
flowchart TD
    A[Incoming Packet] --> B{Valid IP Header?}
    B -- Yes --> C[Check Routing Table]
    B -- No --> D[Drop Packet & Log]
    C --> E[Forward to Interface]
```
