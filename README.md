# 🛰️ LPC2148 CAN Bus Automotive Dashboard

<p align="center">
  <img src="https://img.shields.io/badge/MCU-LPC2148-brightgreen?style=flat-square"/>
  <img src="https://img.shields.io/badge/Architecture-ARM7TDMI-blue?style=flat-square"/>
  <img src="https://img.shields.io/badge/Protocol-CAN%20Bus-orange?style=flat-square"/>
  <img src="https://img.shields.io/badge/Language-Embedded%20C-lightgrey?style=flat-square"/>
  <img src="https://img.shields.io/badge/HAL-None%20%E2%80%94%20Register%20Level-red?style=flat-square"/>
</p>

> A two-node CAN bus communication system simulating an automotive ECU network on the **LPC2148 (ARM7TDMI)** microcontroller. Node A reads physical inputs and broadcasts CAN frames; Node B receives
  them via interrupt and drives an LCD display and GPIO-controlled LEDs — all at the hardware register level with no HAL or library abstraction.

---

## 📐 System Architecture

```
┌─────────────────────────────────┐         ┌─────────────────────────────────┐
│           NODE A                │         │           NODE B                │
│       (Transmitter ECU)         │         │       (Receiver ECU)            │
│                                 │         │                                 │
│  EINT0 → Right Indicator flag   │         │  CAN2 RX ISR fires on frame     │
│  EINT1 → Left  Indicator flag   │◄───────►│  Decode by message ID           │
│  EINT2 → Headlight flag         │  CAN Bus│  LCD: speed display             │
│  Timer1 → ADC sample flag       │ 125kbps │  GPIO P0.17 → Left indicator    │
│                                 │         │  GPIO P0.18 → Headlight         │
│  Main loop: poll flags          │         │  GPIO P0.19 → Right indicator   │
│  → can2_tx(frame)               │         │  250ms blink loops              │
└─────────────────────────────────┘         └─────────────────────────────────┘
           LPC2148 #1                                   LPC2148 #2
        (C2BTR = 0x001C001D)                   (AF filter: 0x212–0x216)
```

---

## 📡 CAN Frame Map

| CAN ID  | Signal           | `byteA` Values       | Trigger Source | Action on Node B                    |
|---------|------------------|----------------------|----------------|-------------------------------------|
| `0x212` | Left indicator   | `0x2` ON / `0x3` OFF | EINT1          | 250ms blink loop — GPIO P0.17       |
| `0x213` | Headlight        | `0x4` ON / `0x5` OFF | EINT2          | LCD glyph + GPIO P0.18 toggle       |
| `0x214` | Right indicator  | `0x6` ON / `0x7` OFF | EINT0          | 250ms blink loop — GPIO P0.19       |
| `0x215` | Vehicle speed    | ADC ch2 (0–1023)     | Timer1 (1s)    | LCD: `SPEED: XX Kmph`               |
| `0x216` | Engine temp      | ADC ch1 (0–1023)     | Timer1 (1s)    | LCD display *(commented out)*       |

Speed is scaled as: `per = (adc_reading / 1023.0) × 100` → displayed as Kmph.

---

## 🔧 Key Register Configuration

```c
/* CAN2 bit timing — 125kbps @ 15MHz PCLK (VPBDIV=1) */
C2BTR = 0x001C001D;

/* Node A — bypass acceptance filter, receive all */
AFMR = 0;

/* Node B — explicit ID filter, accept 0x212..0x216 only */
SFF_sa = 0;   ENDofTable = 0xC;
SFF_GRP_sa = 0xC;  EFF_sa = 0xC;  EFF_GRP_sa = 0xC;
AFMR = 2;   /* FullCAN mode */

/* External interrupt — falling-edge sensitive */
EXTMODE  |= 0x7;   /* EINT0, EINT1, EINT2 edge mode */
EXTPOLAR  = 0;     /* falling edge */

/* Timer1 — 1-second periodic interrupt */
T1PR  = pclk - 1;  /* prescaler: tick every 1µs */
T1MR0 = 1;         /* match at count 1             */
T1MCR = 3;         /* interrupt + reset on match   */

/* ADC — simultaneous channel enable, start conversion */
ADCR |= (1 << ch_num);   /* select channel */
ADCR |= (1 << 24);       /* start          */
while (DONE == 0);        /* poll ADDR[31]  */
result = (ADDR >> 6) & 0x3FF;
```

---

## 📁 File Structure

```
Working_Project/
├── NodeA/                        # Transmitter ECU
│   ├── main.c                    # Flag-polling loop, CAN TX dispatch
│   ├── can_drive.c               # can2_init(), can2_tx(), can2_rx()
│   ├── adc_driver.c              # adc_init(), adc_read() — polling mode
│   ├── timer_interrupt.c         # Timer1 VIC config + 1s ISR
│   ├── eint0.c                   # EINT0 ISR → flag1 (right indicator)
│   ├── eint1.c                   # EINT1 ISR → flag2 (left indicator)
│   ├── eint2.c                   # EINT2 ISR → flag3 (headlight)
│   ├── delay.c                   # delay_ms(), delay_sec()
│   └── header.h                  # typedefs, CAN2 struct, extern decls
│
└── NodeB/                        # Receiver ECU
    ├── main.c                    # CAN RX decode loop, LCD + LED control
    ├── can2_rx.drive.c           # can2_init() with AF filter, can2_tx/rx
    ├── can_tx.c                  # CAN2_RX_Handler ISR, VIC config
    ├── lcd_drive.c               # lcd_init(), CGRAM custom glyphs, lcd_integer()
    ├── delay.c                   # delay_ms(), delay_sec()
    └── header.h                  # typedefs, CAN2 struct, LCD/GPIO externs
```

---

## ⚡ Interrupt Architecture

```
Node A — Interrupt Sources
──────────────────────────
VICVectAddr0  →  EINT1_Handler   (VIC slot 0, IRQ 15) → flag2 = 1
VICVectAddr1  →  EINT0_Handler   (VIC slot 1, IRQ 14) → flag1 = 1
VICVectAddr2  →  TIMER1_Handler  (VIC slot 2, IRQ  5) → flag  = 1
VICVectAddr3  →  EINT2_Handler   (VIC slot 3, IRQ 16) → flag3 = 1

Node B — Interrupt Sources
──────────────────────────
VICVectAddr2  →  CAN2_RX_Handler (VIC slot 2, IRQ 27) → reads frame, flag = 1
```

All ISRs follow the LPC21xx `__irq` convention: clear the peripheral flag, then write `VICVectAddr = 0` to signal end-of-interrupt to the VIC.

---

## 🛠️ Hardware Required

| Component | Qty | Notes |
|---|---|---|
| LPC2148 development board | 2 | One per node |
| CAN transceiver (MCP2551 / SN65HVD230) | 2 | 3.3V or 5V compatible |
| 16×2 LCD display | 1 | Node B only |
| Push-buttons | 3 | Node A — EINT0/1/2 |
| LEDs | 3 | Node B — headlight, left/right indicators |
| Potentiometers (10kΩ) | 2 | Node A ADC ch1 & ch2 (speed + temp sim) |
| 120Ω resistors | 2 | CAN bus line termination (each end) |
| Connecting wires | — | CANH/CANL twisted pair recommended |

---

## 🚀 Build & Flash

This project targets the **Keil µVision** toolchain (or any ARM7TDMI-compatible C compiler).

1. Open each Node folder as a separate Keil project.
2. Add all `.c` files and the `header.h` to the project.
3. Set target device to **LPC2148**, XTAL = **12 MHz**.
4. Build → flash via JTAG or ISP (FlashMagic).
5. Connect the two boards: `CANH–CANH`, `CANL–CANL`, common GND.
6. Power both boards; Node B LCD should show `SPEED: 0 Kmph` on startup.

---



## 👤 Author

**Sandeep Thakur** — B.Tech ECE, NIT Sikkim (2025)  
GitHub: [@sandeep-1901](https://github.com/sandeep-1901) &nbsp;|&nbsp; Email: sandeeptha055@gmail.com
