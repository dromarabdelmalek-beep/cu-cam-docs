# SLCam Hardware Components and Architecture

## Overview

This document provides a comprehensive description of the SLCam hardware design, including all major components, electrical specifications, PCB architecture, and mechanical integration. It serves as a reference for hardware developers, system integrators, and anyone seeking to understand or modify the SLCam hardware.

**Version:** 0.2.9
**Organization:** SpaceLab-UFSC
**License:** CERN Open Hardware License v2.0

---

## 1. System Block Diagram

```
┌────────────────────────────────────────────────────────────────────┐
│                         SLCam System                               │
└────────────────────────────────────────────────────────────────────┘

┌──────────────┐    ┌─────────────────────────────────────────┐
│   8 MHz      │───►│         STM32F103C8T6                  │
│   Crystal    │    │      ARM Cortex-M3 MCU                  │
└──────────────┘    │   - 72 MHz CPU                          │
                    │   - 64 KB Flash                         │
                    │   - 20 KB RAM                           │
                    └──────┬─────┬─────┬─────┬─────┬──────────┘
                           │     │     │     │     │
        ┌──────────────────┘     │     │     │     └──────────────────┐
        │                        │     │     │                        │
        │ I2C                    │SPI1 │SPI2 │ CAN                    │ UART
        ▼                        ▼     ▼     ▼                        ▼
┌───────────────┐      ┌──────────────────┐  ┌─────────────┐  ┌─────────────┐
│   OV2640      │      │    W25Q128       │  │  TCAN330    │  │  External   │
│ Camera Sensor │      │  Flash Memory    │  │  CAN Trans  │  │  Connector  │
│  (2MP CMOS)   │      │    (16 MB)       │  │             │  │  (Debug)    │
└───────────────┘      └──────────────────┘  └─────────────┘  └─────────────┘
        │                                             │
        │                                             │
        ▼                                             ▼
┌───────────────┐                              ┌─────────────┐
│   M12 Lens    │                              │  CAN Bus    │
│   (6mm, 68°)  │                              │ Connector   │
└───────────────┘                              └─────────────┘

┌──────────────────────────────────────────────────────────────┐
│                      Power System                            │
└──────────────────────────────────────────────────────────────┘

┌─────────────┐      ┌──────────────┐      ┌─────────────────┐
│  Input      │─────►│  TPS2010AD   │─────►│  3.3V Rail      │
│  3.3V (Bus) │      │  Load Switch │      │  (All ICs)      │
└─────────────┘      └──────────────┘      └─────────────────┘
```

---

## 2. Core Components

### 2.1 Microcontroller (STM32F103C8T6)

#### 2.1.1 General Specifications

| Parameter | Value | Notes |
|-----------|-------|-------|
| **Manufacturer** | STMicroelectronics | - |
| **Part Number** | STM32F103C8T6 | "Blue Pill" variant |
| **Architecture** | ARM Cortex-M3 | 32-bit RISC |
| **Core Frequency** | 72 MHz max | Using 8 MHz crystal with PLL |
| **Flash Memory** | 64 KB | Program storage |
| **RAM** | 20 KB | Data memory (SRAM) |
| **Package** | LQFP48 | 7×7 mm, 0.5 mm pitch |
| **GPIO Pins** | 37 | Across 5 ports (A, B, C, D, E*) |
| **Operating Voltage** | 2.0 - 3.6V | Nominal: 3.3V |
| **Operating Temperature** | -40°C to +85°C | Commercial grade |

**Note:** Port E has limited pins on LQFP48 package.

---

#### 2.1.2 Memory Map

```
0x0800 0000  ┌───────────────────┐
             │  Flash Memory     │
             │  (64 KB)          │
             │                   │
             │  - Vector Table   │
             │  - Application    │
             │  - Constants      │
0x0801 0000  └───────────────────┘

0x2000 0000  ┌───────────────────┐
             │  SRAM             │
             │  (20 KB)          │
             │                   │
             │  - .data          │
             │  - .bss           │
             │  - Heap           │
             │  - Stack          │
0x2000 5000  └───────────────────┘

0x4000 0000  ┌───────────────────┐
             │  Peripherals      │
             │  (APB1, APB2, AHB)│
             │                   │
             │  - GPIO           │
             │  - UART, CAN, I2C │
             │  - SPI, ADC, etc. │
0x5000 0000  └───────────────────┘

0xE000 0000  ┌───────────────────┐
             │  Cortex-M3 System │
             │  - NVIC, SysTick  │
             │  - Debug, MPU     │
0xE010 0000  └───────────────────┘
```

---

#### 2.1.3 Peripheral Summary

| Peripheral | Quantity | Features | Used In SLCam |
|------------|----------|----------|---------------|
| **USART** | 3 | Async serial, IrDA, LIN | UART1 (debug) |
| **SPI** | 2 | Master/slave, up to 18 Mbps | SPI1 (camera), SPI2 (flash) |
| **I2C** | 2 | Standard/fast mode | I2C1 (camera config) |
| **CAN** | 1 | CAN 2.0B, up to 1 Mbps | CAN1 (spacecraft bus) |
| **USB** | 1 | Full-speed device | Not used |
| **ADC** | 2 (12-bit) | 16 channels, 1 μs conversion | Future: sensors |
| **Timers** | 7 | General-purpose, advanced | FreeRTOS tick, future PWM |
| **GPIO** | 37 pins | Up to 50 MHz | Various |
| **DMA** | 7 channels | Memory-to-peripheral | Future: SPI optimization |
| **RTC** | 1 | Calendar, alarms | Not used |
| **IWDG** | 1 | Independent watchdog | Future: safety |
| **WWDG** | 1 | Window watchdog | Not used |

---

#### 2.1.4 Power Consumption

| Mode | Current (Typical) | Frequency | Notes |
|------|-------------------|-----------|-------|
| Run (72 MHz) | 37 mA | 72 MHz | All peripherals off |
| Run (full load) | 50 mA | 72 MHz | With UART, SPI, CAN active |
| Sleep | 11 mA | - | CPU stopped, peripherals active |
| Stop | 24 μA | - | All clocks stopped, RTC active |
| Standby | 2 μA | - | Minimal power, RTC off |

**SLCam Typical Consumption:** ~40 mA (idle), ~140 mA (imaging)

---

#### 2.1.5 Clock System

```
┌──────────────┐
│  HSE (8 MHz) │  External crystal
└───────┬──────┘
        │
        ├─────────────► APB1 Prescaler (÷2) ──► 36 MHz
        │                                        │
        │                                        ├─► UART2-5
        │                                        ├─► I2C1/2
        │                                        ├─► CAN1
        │                                        ├─► SPI2
        │                                        └─► Timers 2-7
        │
        ├──► PLL (×9)
        │        │
        │        ▼
        │   72 MHz ──► AHB Prescaler (÷1) ──► 72 MHz
        │                                      │
        │                                      ├─► CPU (Cortex-M3)
        │                                      ├─► DMA
        │                                      ├─► Flash Controller
        │                                      │
        │                                      └─► APB2 Prescaler (÷1) ──► 72 MHz
        │                                                                   │
        │                                                                   ├─► UART1
        │                                                                   ├─► SPI1
        │                                                                   ├─► ADC1/2
        │                                                                   └─► Timers 1, 8
        │
        └──────────────► (Optional) LSE (32.768 kHz) for RTC
```

---

### 2.2 Image Sensor (OV2640)

#### 2.2.1 General Specifications

| Parameter | Value | Notes |
|-----------|-------|-------|
| **Manufacturer** | OmniVision Technologies | - |
| **Part Number** | OV2640 | CMOS image sensor |
| **Module** | Arducam Mini 2MP Plus | Breakout module |
| **Resolution** | 1600 × 1200 (2 MP max) | UXGA |
| **Pixel Size** | 2.2 × 2.2 μm | - |
| **Active Area** | 3.6 × 2.7 mm | - |
| **Frame Rate** | 15 fps @ UXGA | 30 fps @ VGA |
| **Output Format** | RGB565, YUV, JPEG | JPEG recommended |
| **Interface** | I2C (config), SPI (data) | 2-wire control, 4-wire data |
| **Supply Voltage** | 3.0 - 3.3V | AVDD, DOVDD, DVDD |
| **Power Consumption** | ~100 mA (active) | During image capture |

---

#### 2.2.2 Optical Specifications

| Parameter | Value |
|-----------|-------|
| **Lens Mount** | M12 (S-mount) |
| **Focal Length** | 6 mm (default) |
| **Aperture** | f/2.0 |
| **Field of View (FoV)** | 68° (diagonal) |
| **Focus** | Fixed focus |
| **Minimum Object Distance** | ~1 meter |

---

#### 2.2.3 Image Formats

| Format | Resolution | Bits/Pixel | Size (bytes) | Use Case |
|--------|------------|------------|--------------|----------|
| UXGA | 1600 × 1200 | 16 (RGB565) | 3,840,000 | Full resolution |
| SVGA | 800 × 600 | 16 (RGB565) | 960,000 | Medium resolution |
| VGA | 640 × 480 | 16 (RGB565) | 614,400 | Low resolution |
| QVGA | 320 × 240 | 16 (RGB565) | 153,600 | Thumbnails |
| JPEG | Variable | Compressed | ~50-300 KB | Storage-optimized |

**Recommended Format for SLCam:** JPEG (compressed) to save flash space

---

#### 2.2.4 Interface Details

**I2C Configuration Interface:**
- **Address:** 0x30 (7-bit)
- **Speed:** 100-400 kHz
- **Registers:** 200+ configuration registers

**SPI Data Interface:**
- **Mode:** SPI Mode 0 (CPOL=0, CPHA=0)
- **Clock Speed:** Up to 24 MHz (SLCam uses 18 MHz)
- **Data Format:** Streaming pixel data
- **CS (Chip Select):** Active low

---

#### 2.2.5 Pin Configuration

| Pin | Name | Function | Connection |
|-----|------|----------|------------|
| 1 | VCC | Power | 3.3V |
| 2 | GND | Ground | GND |
| 3 | CS | SPI Chip Select | PA4 (STM32) |
| 4 | MOSI | SPI Master Out | PA7 (STM32) |
| 5 | MISO | SPI Master In | PA6 (STM32) |
| 6 | SCK | SPI Clock | PA5 (STM32) |
| 7 | SDA | I2C Data | PB7 (STM32) |
| 8 | SCL | I2C Clock | PB6 (STM32) |

---

#### 2.2.6 Image Capture Sequence

```
1. Power On
   ├─> Enable 3.3V to sensor module
   └─> Wait 10 ms for stabilization

2. I2C Configuration
   ├─> Write to register 0x12 (reset)
   ├─> Write resolution registers
   ├─> Write format registers (JPEG)
   ├─> Write exposure/gain registers
   └─> Configuration complete

3. Trigger Capture
   ├─> Write to trigger register
   └─> Wait for VSYNC signal

4. Read Image Data (SPI)
   ├─> Assert CS (low)
   ├─> Stream pixel data via SPI MISO
   ├─> De-assert CS (high)
   └─> Image transfer complete

5. Process Image
   ├─> Parse JPEG header
   ├─> Write to flash memory
   └─> Store metadata
```

---

### 2.3 Flash Memory (W25Q128)

#### 2.3.1 General Specifications

| Parameter | Value | Notes |
|-----------|-------|-------|
| **Manufacturer** | Winbond Electronics | - |
| **Part Number** | W25Q128JVSIM | Serial NOR Flash |
| **Capacity** | 128 Mbit (16 MB) | 16,777,216 bytes |
| **Organization** | 256 bytes/page, 4096 pages/sector | - |
| **Interface** | SPI (Standard, Dual, Quad) | SLCam uses standard SPI |
| **Clock Speed** | Up to 104 MHz | SLCam uses 18 MHz |
| **Supply Voltage** | 2.7 - 3.6V | Nominal: 3.3V |
| **Package** | SOIC-8 (208 mil) | 8-pin surface mount |
| **Operating Temperature** | -40°C to +85°C | Industrial grade available |

---

#### 2.3.2 Memory Organization

```
Total: 16 MB
├─> 256 Blocks (64 KB each)
│   └─> 16 Sectors (4 KB each)
│       └─> 16 Pages (256 bytes each)
│
Physical Addresses:
0x000000  ┌──────────────────┐
          │  Sector 0        │  4 KB
0x001000  ├──────────────────┤
          │  Sector 1        │  4 KB
0x002000  ├──────────────────┤
          │  ...             │
          ├──────────────────┤
          │  Sector 4095     │  4 KB
0xFFFFFF  └──────────────────┘
```

---

#### 2.3.3 Performance Characteristics

| Operation | Time | Notes |
|-----------|------|-------|
| Page Program | 0.4 - 3 ms | Typical: 0.7 ms |
| Sector Erase (4 KB) | 45 - 400 ms | Typical: 150 ms |
| Block Erase (64 KB) | 150 - 1000 ms | Typical: 400 ms |
| Chip Erase | 10 - 40 s | Not recommended |
| Read (Standard) | - | Up to 50 MB/s |
| Read (Fast) | - | Up to 104 MB/s |
| Write Endurance | 100,000 cycles | Per sector |
| Data Retention | 20 years | At 25°C |

---

#### 2.3.4 SPI Interface

**Pin Configuration:**

| Pin # | Name | Function | Connection |
|-------|------|----------|------------|
| 1 | /CS | Chip Select | PB12 (STM32) |
| 2 | DO (MISO) | Data Out | PB14 (STM32) |
| 3 | /WP | Write Protect | VCC (disabled) |
| 4 | GND | Ground | GND |
| 5 | DI (MOSI) | Data In | PB15 (STM32) |
| 6 | CLK | Clock | PB13 (STM32) |
| 7 | /HOLD | Hold | VCC (disabled) |
| 8 | VCC | Power | 3.3V |

**SPI Mode:** Mode 0 or Mode 3 (both supported)

---

#### 2.3.5 Command Set

| Command | Hex | Description | Dummy Bytes | Data |
|---------|-----|-------------|-------------|------|
| Write Enable | 0x06 | Enable write operations | 0 | None |
| Write Disable | 0x04 | Disable write operations | 0 | None |
| Read Status 1 | 0x05 | Read SR1 | 0 | 1+ bytes |
| Read Status 2 | 0x35 | Read SR2 | 0 | 1+ bytes |
| Read Data | 0x03 | Standard read | 0 | 1+ bytes |
| Fast Read | 0x0B | Fast read | 1 | 1+ bytes |
| Page Program | 0x02 | Write page (1-256 B) | 0 | 1-256 bytes |
| Sector Erase | 0x20 | Erase 4 KB sector | 0 | None |
| Block Erase 64K | 0xD8 | Erase 64 KB block | 0 | None |
| Chip Erase | 0xC7 | Erase entire chip | 0 | None |
| Power Down | 0xB9 | Enter low-power mode | 0 | None |
| Release Power Down | 0xAB | Exit low-power mode | 0 | None |
| Read JEDEC ID | 0x9F | Manufacturer/device ID | 0 | 3 bytes |
| Read Unique ID | 0x4B | Read 64-bit unique ID | 4 | 8 bytes |

---

#### 2.3.6 Status Register (SR1)

| Bit | Name | Description |
|-----|------|-------------|
| 7 | SRP0 | Status register protect 0 |
| 6 | SEC | Sector protect |
| 5 | TB | Top/bottom protect |
| 4 | BP2 | Block protect bit 2 |
| 3 | BP1 | Block protect bit 1 |
| 2 | BP0 | Block protect bit 0 |
| 1 | WEL | Write enable latch |
| 0 | BUSY | Busy flag (1 = operation in progress) |

---

### 2.4 CAN Transceiver (TCAN330GD)

#### 2.4.1 General Specifications

| Parameter | Value | Notes |
|-----------|-------|-------|
| **Manufacturer** | Texas Instruments | - |
| **Part Number** | TCAN330GD | High-speed CAN FD transceiver |
| **Standard** | ISO 11898-2, CAN FD compatible | - |
| **Data Rate** | Up to 5 Mbps | CAN FD capable, SLCam uses 500 kbps |
| **Bus Voltage Range** | -27V to +40V | Fault protection |
| **Supply Voltage** | 3.0 - 3.6V | Nominal: 3.3V |
| **Package** | SOIC-8 / SOT-23-8 | Small outline |
| **ESD Protection** | ±8 kV (HBM) | Human body model |
| **Operating Temperature** | -40°C to +125°C | Automotive grade |

---

#### 2.4.2 Pin Configuration

| Pin # | Name | Function | Connection |
|-------|------|----------|------------|
| 1 | TXD | Transmit Data Input | PA12 (STM32 CAN_TX) |
| 2 | GND | Ground | GND |
| 3 | VCC | Power Supply | 3.3V |
| 4 | RXD | Receive Data Output | PA11 (STM32 CAN_RX) |
| 5 | VREF | Reference Voltage Output | NC (not used) |
| 6 | CANL | CAN Low Bus Line | CAN Bus Connector |
| 7 | CANH | CAN High Bus Line | CAN Bus Connector |
| 8 | S (Standby) | Standby Control | VCC (normal mode) |

**Standby Pin:**
- **High or Open:** Normal operation
- **Low:** Standby mode (low power, ~5 μA)

---

#### 2.4.3 Electrical Characteristics

| Parameter | Min | Typ | Max | Unit |
|-----------|-----|-----|-----|------|
| Supply Current (Normal) | - | 3 | 5 | mA |
| Supply Current (Standby) | - | 5 | - | μA |
| Differential Output Voltage | 1.5 | 2.0 | 3.0 | V |
| Recessive Output Voltage (CANH-CANL) | -500 | 0 | 50 | mV |
| Common Mode Voltage | 2.0 | 2.5 | 3.0 | V |
| Input Threshold (RXD) | - | - | - | - |
| Propagation Delay (TXD to Bus) | - | 120 | 210 | ns |
| Propagation Delay (Bus to RXD) | - | 90 | 185 | ns |

---

#### 2.4.4 Bus Termination

```
CAN Bus Topology:

Node 1                  Node 2 (SLCam)                Node 3
┌─────┐                    ┌─────┐                   ┌─────┐
│ CAN │                    │ CAN │                   │ CAN │
│ Ctrl│                    │ Ctrl│                   │ Ctrl│
└──┬──┘                    └──┬──┘                   └──┬──┘
   │                          │                         │
   │  CANH ━━━━━━━━━━━━━━━━━━┿━━━━━━━━━━━━━━━━━━━━━━━│
   │                          │                         │
  [120Ω]                      │                      [120Ω]
   │                          │                         │
   │  CANL ━━━━━━━━━━━━━━━━━━┿━━━━━━━━━━━━━━━━━━━━━━━│
   │                          │                         │
  GND                        GND                       GND

Termination Resistors:
- 120Ω resistors at both bus ends
- SLCam (Node 2) does NOT have termination
- Total bus resistance: 60Ω (two 120Ω in parallel)
```

---

### 2.5 Load Switch (TPS2010AD)

#### 2.5.1 General Specifications

| Parameter | Value | Notes |
|-----------|-------|-------|
| **Manufacturer** | Texas Instruments | - |
| **Part Number** | TPS2010AD | Smart load switch |
| **Input Voltage Range** | 2.7 - 5.5V | - |
| **Output Current** | Up to 500 mA | Continuous |
| **On-Resistance** | 150 mΩ (typ) | @ 3.3V |
| **Current Limit** | 700 mA (typ) | Overcurrent protection |
| **Enable Control** | Active high | Logic-controlled |
| **Package** | SOIC-8 | - |
| **Features** | Reverse current blocking, thermal shutdown | - |

---

#### 2.5.2 Application

**Purpose:** Controlled power distribution to camera module and peripherals.

**Pin Configuration:**

| Pin # | Name | Function | Connection |
|-------|------|----------|------------|
| 1 | GND | Ground | GND |
| 2 | IN | Input Voltage | 3.3V Bus |
| 3 | /EN | Enable (active low) | GPIO (STM32) or VCC |
| 4 | /FAULT | Fault Output | NC or GPIO (STM32) |
| 5-8 | OUT | Output Voltage | Camera, sensors |

---

### 2.6 Crystal Oscillator

#### 2.6.1 Specifications

| Parameter | Value |
|-----------|-------|
| **Frequency** | 8.000 MHz |
| **Load Capacitance** | 20 pF |
| **ESR** | < 80Ω |
| **Frequency Tolerance** | ±30 ppm |
| **Temperature Stability** | ±50 ppm (-40°C to +85°C) |
| **Package** | HC-49S or SMD 3.2×2.5mm |
| **Part Number** | ECS-80-10-33-CHN-TR3 (or equivalent) |

---

#### 2.6.2 Oscillator Circuit

```
STM32F103C8T6:

        ┌─────[Rf: 1MΩ]─────┐
        │                   │
        │                   │
    OSC_IN               OSC_OUT
     (PD0)                 (PD1)
        │                   │
        ├────[CL1: 20pF]────┤
        │                   │
        │    [8 MHz XTAL]   │
        │                   │
        └────[CL2: 20pF]────┤
        │                   │
       GND                 GND

Components:
- Rf: Feedback resistor (1 MΩ, often internal)
- CL1, CL2: Load capacitors (20 pF)
- Crystal: 8 MHz, 20 pF load
```

---

## 3. Power System

### 3.1 Power Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     Power Distribution                      │
└─────────────────────────────────────────────────────────────┘

Input: 3.3V from Spacecraft Bus (typ. 300 mA max)
    │
    ├──► C1 (10 μF bulk) ───┬──► C2 (100 nF) ──┐
    │                        │                  │
    ▼                        ▼                  ▼
┌────────────────┐      ┌──────────┐      ┌──────────┐
│  TPS2010AD     │      │ STM32    │      │ Peripherals
│  Load Switch   │      │ VDD pins │      │
│                │      │          │      │
│  IN ──→ OUT    │──────┤ VDD_1    │      │ - W25Q128
│               /│      │ VDD_2    │      │ - TCAN330
│  /EN ──→ GND  │      │ VDD_3    │      │ - Crystal
│               │      └──────────┘      │
│  Current Limit │                       │
│  (700 mA)      │                       │
└────────────────┘                       │
    │                                    │
    ├────────────────────────────────────┘
    │
    ▼
┌────────────────┐
│  OV2640 Camera │
│  VCC           │
│                │
│  (Switchable)  │
└────────────────┘
```

---

### 3.2 Power Budget

| Component | Typical Current | Max Current | Notes |
|-----------|----------------|-------------|-------|
| STM32F103C8T6 | 40 mA | 50 mA | @ 72 MHz, active |
| OV2640 Camera | 100 mA | 150 mA | During image capture |
| W25Q128 Flash | 15 mA | 25 mA | During write operation |
| TCAN330 Transceiver | 3 mA | 5 mA | Normal operation |
| Crystal Oscillator | 1 mA | 1 mA | - |
| Misc (pull-ups, LED) | 5 mA | 10 mA | - |
| **Total (Idle)** | **64 mA** | - | Camera off |
| **Total (Imaging)** | **164 mA** | **241 mA** | Camera active, flash write |

**Margin:** Bus provides 300 mA → **Headroom: ~60 mA (20%)**

---

### 3.3 Decoupling Capacitors

| Location | Capacitance | Type | Purpose |
|----------|-------------|------|---------|
| Power Input | 10 μF | Tantalum | Bulk capacitance |
| Power Input | 100 nF | Ceramic (X7R) | High-frequency noise |
| STM32 VDD_1 | 100 nF | Ceramic (X5R) | Local decoupling |
| STM32 VDD_2 | 100 nF | Ceramic (X5R) | Local decoupling |
| STM32 VDD_3 | 100 nF | Ceramic (X5R) | Local decoupling |
| STM32 VDDA | 1 μF + 100 nF | Ceramic | Analog supply |
| W25Q128 VCC | 100 nF | Ceramic | Flash memory |
| TCAN330 VCC | 100 nF | Ceramic | CAN transceiver |
| OV2640 Module | 10 μF + 100 nF | Ceramic | Camera sensor |

**Placement:** All capacitors should be placed as close as possible to the IC power pins (<5 mm).

---

### 3.4 Power Sequencing

```
Power-On Sequence:

Time 0 ms:     3.3V applied to input
   ↓
Time 1 ms:     TPS2010AD enables output
   ↓           (soft-start ramp ~1 ms)
Time 2 ms:     STM32 VDD stabilizes
   ↓
Time 3 ms:     STM32 reset released (NRST)
   ↓
Time 5 ms:     STM32 exits reset, boots from flash
   ↓
Time 10 ms:    Crystal oscillator stabilizes
   ↓
Time 15 ms:    PLL locks to 72 MHz
   ↓
Time 20 ms:    FreeRTOS scheduler starts
   ↓
Time 100 ms:   Peripherals initialized
   ↓
Time 200 ms:   System fully operational
```

---

## 4. PCB Design

### 4.1 PCB Specifications

| Parameter | Value | Notes |
|-----------|-------|-------|
| **Board Size** | 50 × 50 mm | Approximate, CubeSat compatible |
| **Layers** | 4 | Top, GND, VCC, Bottom |
| **Thickness** | 1.6 mm | Standard |
| **Copper Weight** | 1 oz (35 μm) | Standard |
| **Min Trace Width** | 0.15 mm | For signal traces |
| **Min Spacing** | 0.15 mm | Between traces |
| **Via Size** | 0.3 mm drill, 0.6 mm pad | Standard |
| **Soldermask** | Green (standard) | LPI (Liquid Photo Imageable) |
| **Silkscreen** | White | Component designators |
| **Surface Finish** | ENIG (Electroless Nickel Immersion Gold) | Lead-free, space-rated |

---

### 4.2 Layer Stackup

```
┌─────────────────────────────────────┐
│  Top Layer (Signal)                 │  Components, signal routing
├─────────────────────────────────────┤
│  Layer 2 (Ground Plane)             │  Solid GND pour, minimal cuts
├─────────────────────────────────────┤
│  Layer 3 (Power Plane)              │  3.3V pour, decoupling
├─────────────────────────────────────┤
│  Bottom Layer (Signal)              │  Signal routing, some components
└─────────────────────────────────────┘
```

---

### 4.3 Design Guidelines

#### 4.3.1 Power Routing

- **Power Plane:** Layer 3 is solid 3.3V pour
- **Ground Plane:** Layer 2 is solid GND (avoid cuts)
- **Trace Width (Power):** Minimum 0.5 mm for power distribution
- **Via Stitching:** Multiple vias connect planes (reduce impedance)

#### 4.3.2 Signal Routing

- **Differential Pairs (CAN):** 120Ω impedance, matched length
- **SPI Traces:** Keep short (<50 mm), avoid sharp corners
- **I2C Traces:** Keep short, 4.7kΩ pull-ups close to signals
- **UART Traces:** Minimal EMI concern, standard routing

#### 4.3.3 High-Speed Signals

| Signal | Max Frequency | Impedance | Notes |
|--------|---------------|-----------|-------|
| SPI Clock | 18 MHz | 50Ω (single-ended) | Keep < 50 mm |
| CAN (CANH/CANL) | 500 kbps | 120Ω (differential) | Match length ±5 mm |
| Crystal OSC | 8 MHz | - | Short traces, guard ring |

#### 4.3.4 Grounding

- **Single-Point Ground:** All grounds connect to Layer 2 (GND plane)
- **Analog Ground (VSSA):** Connected via ferrite bead to digital GND
- **No Ground Loops:** Avoid creating return path loops

---

### 4.4 Component Placement

```
Top View (50 × 50 mm):

┌───────────────────────────────────────────────────┐
│                                                   │
│  [J4: SWD]     [STM32F103C8T6]     [8MHz XTAL]   │
│                      IC1                          │
│                                                   │
│  [J2: UART]    [W25Q128]  [TCAN330]  [J3: CAN]   │
│                  IC2         IC3                  │
│                                                   │
│  [TPS2010]                                        │
│    IC4            [Decoupling Caps]               │
│                                                   │
│  [J5: Camera Connector (8-pin)]                   │
│                                                   │
│  [J1: SPI Expansion (6-pin)]                      │
│                                                   │
│              [LED]  [Reset Button]                │
│                                                   │
└───────────────────────────────────────────────────┘

Component Grouping:
- MCU and support components (center)
- Communication ICs on edges near connectors
- Power components on left side
- Camera interface on bottom
```

---

## 5. Mechanical Integration

### 5.1 Enclosure

| Parameter | Value | Material |
|-----------|-------|----------|
| **Material** | Aluminum 6061-T6 | Anodized |
| **Dimensions** | 55 × 55 × 25 mm | Approximate |
| **Wall Thickness** | 2 mm | - |
| **Mounting** | 4× M3 threaded inserts | CubeSat rails compatible |
| **Finish** | Black anodize | Type II, MIL-A-8625 |
| **Lens Opening** | 12 mm diameter | M12 lens clearance |

---

### 5.2 Thermal Management

| Aspect | Design Feature |
|--------|----------------|
| **Heat Sources** | STM32 (0.5W), OV2640 (0.3W) |
| **Heat Sink** | Aluminum enclosure acts as passive heat sink |
| **Thermal Interface** | Thermal pad between STM32 and case (optional) |
| **Operating Range** | 0°C to +50°C (typical mission) |
| **Survival Range** | -40°C to +85°C (all components rated) |

---

### 5.3 Mounting and Integration

**CubeSat PC/104 Stack:**

```
┌────────────────────────────────────┐
│  Main OBC (On-Board Computer)     │
├────────────────────────────────────┤
│  Power Module                      │
├────────────────────────────────────┤
│  Communication Module              │
├────────────────────────────────────┤
│  SLCam Payload ◄────────────────┐  │
│  - Mounted on CubeSat rails     │  │
│  - CAN bus connection           │  │
│  - Lens pointing outward        │  │
└────────────────────────────────────┘
```

**Mounting Points:**
- 4× M3 screws at corners
- Alignment with CubeSat 10×10 cm rail grid
- Clearance for connectors on sides

---

## 6. Environmental Specifications

### 6.1 Operating Conditions

| Parameter | Min | Typ | Max | Unit |
|-----------|-----|-----|-----|------|
| Ambient Temperature | 0 | 25 | 50 | °C |
| Storage Temperature | -40 | - | 85 | °C |
| Relative Humidity | 0 | - | 95 | % (non-condensing) |
| Pressure | Vacuum | - | 1 atm | - |

---

### 6.2 Mechanical Specifications

| Parameter | Value | Standard |
|-----------|-------|----------|
| Vibration (Random) | 14.1 Grms | NASA-STD-7001 |
| Shock | 100 G, 6 ms half-sine | - |
| Acoustic | 140 dB SPL | Launch environment |

---

## 7. Bill of Materials (BOM) Summary

| Designator | Part Number | Description | Qty | Manufacturer |
|------------|-------------|-------------|-----|--------------|
| U1 | STM32F103C8T6 | ARM Cortex-M3 MCU | 1 | STMicroelectronics |
| U2 | W25Q128JVSIM | 128 Mbit Flash | 1 | Winbond |
| U3 | TCAN330GD | CAN Transceiver | 1 | Texas Instruments |
| U4 | TPS2010AD | Load Switch | 1 | Texas Instruments |
| X1 | ECS-80-10-33-CHN-TR3 | 8 MHz Crystal | 1 | ECS Inc. |
| J1 | 53261-0671 | PicoBlade 6-pin | 1 | Molex |
| J2 | 53261-0371 | PicoBlade 3-pin | 1 | Molex |
| J3 | 53261-0371 | PicoBlade 3-pin | 1 | Molex |
| J4 | - | 4-pin header | 1 | Generic |
| J5 | - | 8-pin header | 1 | Generic |
| C1 | - | 10 μF Tantalum | 1 | - |
| C2-C10 | - | 100 nF Ceramic | 9 | - |
| R1-R4 | - | 4.7kΩ Resistor | 4 | - |
| D1 | - | LED (Green) | 1 | - |
| SW1 | - | Tactile Switch | 1 | - |
| Camera | Arducam Mini 2MP | OV2640 Module | 1 | Arducam |
| Lens | - | M12 6mm f/2.0 | 1 | - |

**Total Component Count:** ~40 (excluding passives)

---

## 8. Design Files

### 8.1 Hardware Repository

**Location:** `/hardware/` directory in SLCam repository

**Contents:**
- KiCAD schematic (`.kicad_sch`)
- KiCAD PCB layout (`.kicad_pcb`)
- BOM (`.csv`)
- Gerber files (for manufacturing)
- 3D models (`.step`)

---

### 8.2 Mechanical Design

**Location:** `/mechanical/` directory

**Contents:**
- Enclosure design (SolidWorks, STEP format)
- Mounting bracket drawings
- Assembly instructions

---

## 9. Compliance and Standards

### 9.1 Space Mission Standards

| Standard | Description | Compliance |
|----------|-------------|------------|
| **ECSS-E-ST-50-12C** | SpaceWire links | Not applicable |
| **ECSS-Q-ST-60** | Electrical components | Partial (COTS parts) |
| **NASA-STD-8739.3** | Soldering requirements | Yes (IPC-A-610 Class 2) |
| **CubeSat Design Spec** | Mechanical/electrical | Yes (planned) |

---

### 9.2 Regulatory Compliance

- **RoHS:** Not applicable (space mission exemption)
- **FCC/CE:** Not required (spacecraft payload)
- **ITAR:** Export-controlled (verify before distribution)

---

## 10. Future Hardware Enhancements

### 10.1 Planned Upgrades

1. **Radiation-Hardened Components**
   - Replace COTS STM32 with rad-hard variant (e.g., Vorago VA10820)
   - Use rad-tolerant flash memory

2. **Redundancy**
   - Dual MCU configuration (cold standby)
   - Redundant power paths

3. **Sensor Expansion**
   - Temperature sensors (MLX90614, TMP117)
   - Magnetometer (future ADCS integration)
   - Sun sensor (photodiodes)

4. **Power Optimization**
   - Solar panel interface
   - Battery backup for RTC

---

**Document Version:** 1.0
**Last Updated:** 2025-11-18
**Author:** SLCam Development Team
