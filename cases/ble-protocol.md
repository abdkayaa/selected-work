# BLE/RFCOMM protocol map

**Problem.** A pair of earbuds exposed feature control only through a mobile app. I wanted a Windows control path.

**Constraints.** Bluetooth Classic RFCOMM/SPP; no public spec for the model; my own device; Gadgetbridge as the open-source reference.

**What I built.**

- Captured the control channel and mapped the frame header, sequence, length and payload.
- Cross-checked the framing against Gadgetbridge's implementation.
- Identified the feature query/set commands used by the app.
- Built a Windows RFCOMM client prototype around the map.

```mermaid
sequenceDiagram
  participant W as Windows client
  participant E as Earbuds
  W->>E: RFCOMM connect (SPP)
  W->>E: feature query
  E-->>W: frame (seq, length, payload)
  W->>E: feature set
```

**Result.** A protocol map and a client prototype for the control channel, not a finished product.

**Stack.** Python, Windows, RFCOMM.

**Withheld.** Device identifiers, full opcode table and vendor internals.
