# Photobooth: Architecture Diagrams

## Hardware Architecture

```mermaid
flowchart LR
    PB[USB Power Bank<br/>5V / 2.5A+] -->|power| PI[Raspberry Pi 3B]
    PI -->|DSI ribbon + 5V| SCREEN[7in Touchscreen]
    PI -->|CSI ribbon cable| CAM[Pi Camera Module v2]
    PI -->|GPIO pin + Ground| BTN[Arcade Push Button]
    PI -->|USB| PRINTER[Thermal Printer<br/>ESC/POS]

    style PB fill:#F5F3EE,stroke:#131210
    style PI fill:#F5F3EE,stroke:#131210
    style SCREEN fill:#F5F3EE,stroke:#131210
    style CAM fill:#F5F3EE,stroke:#131210
    style BTN fill:#F5F3EE,stroke:#131210
    style PRINTER fill:#F5F3EE,stroke:#131210
```

---

## Software Flow

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Countdown: button pressed
    Countdown --> Capturing: countdown finishes
    Capturing --> Processing: photo captured
    Processing --> Printing: image dithered
    Printing --> Idle: print complete
```
