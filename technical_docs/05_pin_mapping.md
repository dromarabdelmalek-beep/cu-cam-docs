# SLCam Pin Mapping

## Overview

This document provides a complete pin assignment reference for the STM32F103C8T6 microcontroller in the SLCam system. It includes GPIO configurations, alternate function assignments, and electrical specifications for all pins.

**Version:** 0.2.9
**Microcontroller:** STM32F103C8T6 (LQFP48 package)
**Total GPIO Pins:** 37 (across 5 ports: A, B, C, D, E)

---

## 1. Pin Summary Table

| Pin # | Port | Name | Function | Direction | Config | Speed | Alt Function | Connected To |
|-------|------|------|----------|-----------|--------|-------|--------------|--------------|
| 1 | - | VBAT | Power | - | - | - | Battery backup | VDD (3.3V) |
| 2 | C | PC13 | GPIO | Output | Push-Pull | 2 MHz | - | Heartbeat LED |
| 3 | C | PC14 | OSC32_IN | Input | - | - | RTC Crystal | 32.768 kHz (if used) |
| 4 | C | PC15 | OSC32_OUT | Output | - | - | RTC Crystal | 32.768 kHz (if used) |
| 5 | - | OSC_IN | Input | - | - | - | HSE Crystal | 8 MHz Crystal |
| 6 | - | OSC_OUT | Output | - | - | - | HSE Crystal | 8 MHz Crystal |
| 7 | - | NRST | Reset | Input | - | - | System Reset | Reset Button / JTAG |
| 8 | - | VSSA | Power | - | - | - | Analog Ground | GND |
| 9 | - | VDDA | Power | - | - | - | Analog Supply | 3.3V |
| 10 | A | PA0 | GPIO | Available | - | - | ADC12_IN0 | Future: Sensor |
| 11 | A | PA1 | GPIO | Available | - | - | ADC12_IN1 | Future: Sensor |
| 12 | A | PA2 | GPIO | Available | - | - | USART2_TX | Future: UART2 |
| 13 | A | PA3 | GPIO | Available | - | - | USART2_RX | Future: UART2 |
| 14 | A | PA4 | SPI1_NSS | Output | Push-Pull | 50 MHz | GPIO | OV2640 CS |
| 15 | A | PA5 | SPI1_SCK | Output | Alt Push-Pull | 50 MHz | SPI1 | OV2640 SCK |
| 16 | A | PA6 | SPI1_MISO | Input | Floating | - | SPI1 | OV2640 MISO |
| 17 | A | PA7 | SPI1_MOSI | Output | Alt Push-Pull | 50 MHz | SPI1 | OV2640 MOSI |
| 18 | B | PB0 | GPIO | Available | - | - | ADC12_IN8 | Future: Sensor |
| 19 | B | PB1 | GPIO | Available | - | - | ADC12_IN9 | Future: Sensor |
| 20 | B | PB2 | BOOT1 | Input | - | - | Boot Config | GND (boot from flash) |
| 21 | B | PB10 | I2C2_SCL | Available | - | - | I2C2 | Future: I2C2 |
| 22 | B | PB11 | I2C2_SDA | Available | - | - | I2C2 | Future: I2C2 |
| 23 | - | VSS_1 | Power | - | - | - | Ground | GND |
| 24 | - | VDD_1 | Power | - | - | - | Supply | 3.3V |
| 25 | B | PB12 | SPI2_NSS | Output | Push-Pull | 50 MHz | GPIO | W25Q128 CS |
| 26 | B | PB13 | SPI2_SCK | Output | Alt Push-Pull | 50 MHz | SPI2 | W25Q128 SCK |
| 27 | B | PB14 | SPI2_MISO | Input | Floating | - | SPI2 | W25Q128 MISO |
| 28 | B | PB15 | SPI2_MOSI | Output | Alt Push-Pull | 50 MHz | SPI2 | W25Q128 MOSI |
| 29 | A | PA8 | GPIO | Available | - | - | MCO | Future: Clock Out |
| 30 | A | PA9 | USART1_TX | Output | Alt Push-Pull | 50 MHz | USART1 | Debug UART TX |
| 31 | A | PA10 | USART1_RX | Input | Pull-Up | - | USART1 | Debug UART RX |
| 32 | A | PA11 | CAN_RX | Input | Pull-Up | - | CAN1 | CAN Bus RX |
| 33 | A | PA12 | CAN_TX | Output | Alt Push-Pull | 50 MHz | CAN1 | CAN Bus TX |
| 34 | A | PA13 | SWDIO | I/O | - | - | SWD | Programming |
| 35 | - | VSS_2 | Power | - | - | - | Ground | GND |
| 36 | - | VDD_2 | Power | - | - | - | Supply | 3.3V |
| 37 | A | PA14 | SWCLK | Input | - | - | SWD | Programming |
| 38 | A | PA15 | GPIO | Available | - | - | JTDI | Future: GPIO |
| 39 | B | PB3 | GPIO | Available | - | - | JTDO | Future: GPIO |
| 40 | B | PB4 | GPIO | Available | - | - | NJTRST | Future: GPIO |
| 41 | B | PB5 | GPIO | Available | - | - | - | Future: GPIO |
| 42 | B | PB6 | I2C1_SCL | Available | - | - | I2C1 | Future: OV2640 Config |
| 43 | B | PB7 | I2C1_SDA | Available | - | - | I2C1 | Future: OV2640 Config |
| 44 | - | BOOT0 | Input | - | - | - | Boot Config | GND (boot from flash) |
| 45 | B | PB8 | GPIO | Available | - | - | - | Future: GPIO |
| 46 | B | PB9 | GPIO | Available | - | - | - | Future: GPIO |
| 47 | - | VSS_3 | Power | - | - | - | Ground | GND |
| 48 | - | VDD_3 | Power | - | - | - | Supply | 3.3V |

---

## 2. Port-by-Port Breakdown

### 2.1 Port A (GPIOA)

**Total Pins:** 16 (PA0-PA15)

| Pin | Function | Status | Mode | Direction | Speed | Notes |
|-----|----------|--------|------|-----------|-------|-------|
| PA0 | GPIO / ADC0 | Available | - | - | - | Future: Temperature sensor |
| PA1 | GPIO / ADC1 | Available | - | - | - | Future: Voltage monitor |
| PA2 | USART2_TX | Available | - | - | - | Reserved for UART2 |
| PA3 | USART2_RX | Available | - | - | - | Reserved for UART2 |
| PA4 | SPI1_NSS (OV2640 CS) | Planned | Output | Output | 50 MHz | Camera chip select |
| PA5 | SPI1_SCK (OV2640) | Planned | Alt Function | Output | 50 MHz | Camera SPI clock |
| PA6 | SPI1_MISO (OV2640) | Planned | Input | Input | - | Camera SPI data in |
| PA7 | SPI1_MOSI (OV2640) | Planned | Alt Function | Output | 50 MHz | Camera SPI data out |
| PA8 | GPIO / MCO | Available | - | - | - | Future: Clock output |
| PA9 | USART1_TX | **In Use** | Alt Function | Output | 50 MHz | Debug UART transmit |
| PA10 | USART1_RX | **In Use** | Input Pull-Up | Input | - | Debug UART receive |
| PA11 | CAN_RX | Planned | Input Pull-Up | Input | - | CAN bus receive |
| PA12 | CAN_TX | Planned | Alt Function | Output | 50 MHz | CAN bus transmit |
| PA13 | SWDIO | **In Use** | SWD | I/O | - | Programming interface |
| PA14 | SWCLK | **In Use** | SWD | Input | - | Programming clock |
| PA15 | GPIO / JTDI | Available | - | - | - | Future: General purpose |

**Port A Usage:** 6/16 pins allocated (37.5%), 10 available

---

### 2.2 Port B (GPIOB)

**Total Pins:** 16 (PB0-PB15)

| Pin | Function | Status | Mode | Direction | Speed | Notes |
|-----|----------|--------|------|-----------|-------|-------|
| PB0 | GPIO / ADC8 | Available | - | - | - | Future: Analog input |
| PB1 | GPIO / ADC9 | Available | - | - | - | Future: Analog input |
| PB2 | BOOT1 | Fixed | - | Input | - | Boot mode select (tied to GND) |
| PB3 | GPIO / JTDO | Available | - | - | - | Future: General purpose |
| PB4 | GPIO / NJTRST | Available | - | - | - | Future: General purpose |
| PB5 | GPIO | Available | - | - | - | Future: General purpose |
| PB6 | I2C1_SCL | Planned | Open-Drain | Output | 50 MHz | Camera I2C clock |
| PB7 | I2C1_SDA | Planned | Open-Drain | I/O | 50 MHz | Camera I2C data |
| PB8 | GPIO | Available | - | - | - | Future: General purpose |
| PB9 | GPIO | Available | - | - | - | Future: General purpose |
| PB10 | I2C2_SCL | Available | - | - | - | Reserved for I2C2 |
| PB11 | I2C2_SDA | Available | - | - | - | Reserved for I2C2 |
| PB12 | SPI2_NSS (Flash CS) | Planned | Output | Output | 50 MHz | Flash chip select |
| PB13 | SPI2_SCK (Flash) | Planned | Alt Function | Output | 50 MHz | Flash SPI clock |
| PB14 | SPI2_MISO (Flash) | Planned | Input | Input | - | Flash SPI data in |
| PB15 | SPI2_MOSI (Flash) | Planned | Alt Function | Output | 50 MHz | Flash SPI data out |

**Port B Usage:** 6/16 pins allocated (37.5%), 10 available

---

### 2.3 Port C (GPIOC)

**Total Pins:** 3 (PC13-PC15) - Limited on LQFP48 package

| Pin | Function | Status | Mode | Direction | Speed | Notes |
|-----|----------|--------|------|-----------|-------|-------|
| PC13 | Heartbeat LED | **In Use** | Output | Output | 2 MHz | Status indicator (active low) |
| PC14 | OSC32_IN | Available | - | - | - | 32.768 kHz RTC crystal (optional) |
| PC15 | OSC32_OUT | Available | - | - | - | 32.768 kHz RTC crystal (optional) |

**Port C Usage:** 1/3 pins allocated (33%), 2 available

**Note:** PC13-PC15 have limited drive capability (max 2 mA). Not suitable for high-current loads.

---

### 2.4 Port D (GPIOD)

**Total Pins:** 2 (PD0-PD1) - Limited on LQFP48 package

| Pin | Function | Status | Mode | Direction | Speed | Notes |
|-----|----------|--------|------|-----------|-------|-------|
| PD0 | OSC_IN | **In Use** | - | Input | - | 8 MHz crystal input |
| PD1 | OSC_OUT | **In Use** | - | Output | - | 8 MHz crystal output |

**Port D Usage:** 2/2 pins allocated (100%), 0 available

**Note:** PD0 and PD1 are dedicated to the external crystal oscillator (HSE).

---

### 2.5 Port E (GPIOE)

**Not available on LQFP48 package.** Only present on larger packages (LQFP64, LQFP100).

---

## 3. Detailed Pin Descriptions

### 3.1 Power Pins

| Pin # | Name | Type | Connection | Voltage | Notes |
|-------|------|------|------------|---------|-------|
| 1 | VBAT | Power | VDD | 1.8-3.6V | RTC backup (tied to VDD if RTC not used) |
| 9 | VDDA | Power | 3.3V | 2.0-3.6V | Analog supply (connect to VDD via ferrite bead) |
| 24 | VDD_1 | Power | 3.3V | 2.0-3.6V | Digital supply |
| 36 | VDD_2 | Power | 3.3V | 2.0-3.6V | Digital supply |
| 48 | VDD_3 | Power | 3.3V | 2.0-3.6V | Digital supply |
| 8 | VSSA | Power | GND | 0V | Analog ground |
| 23 | VSS_1 | Power | GND | 0V | Digital ground |
| 35 | VSS_2 | Power | GND | 0V | Digital ground |
| 47 | VSS_3 | Power | GND | 0V | Digital ground |

**Decoupling Requirements:**
- **Each VDD pin:** 100 nF ceramic capacitor to GND (close to pin)
- **VDDA pin:** 1 μF + 100 nF to VSSA (ferrite bead from VDD)
- **Bulk capacitance:** 10 μF tantalum near MCU

---

### 3.2 Clock Pins

#### High-Speed External Crystal (HSE)

| Pin # | Name | Function | Connection |
|-------|------|----------|------------|
| 5 | OSC_IN (PD0) | HSE Input | 8 MHz crystal + 20 pF load capacitor to GND |
| 6 | OSC_OUT (PD1) | HSE Output | 8 MHz crystal + 20 pF load capacitor to GND |

**Crystal Specifications:**
- **Frequency:** 8 MHz
- **Load Capacitance:** 20 pF
- **ESR:** < 80Ω
- **Part Number:** ECS-80-10-33-CHN-TR3

**Circuit:**

```
         ┌────[20pF]────GND
         │
OSC_IN ──┤
         │   [8 MHz]
         ├─────────────┤
         │   Crystal   │
OSC_OUT ─┤             │
         │             │
         └────[20pF]────GND
```

#### Low-Speed External Crystal (LSE) - Optional

| Pin # | Name | Function | Connection |
|-------|------|----------|------------|
| 3 | OSC32_IN (PC14) | LSE Input | 32.768 kHz crystal (if RTC used) |
| 4 | OSC32_OUT (PC15) | LSE Output | 32.768 kHz crystal (if RTC used) |

**Status:** Not used in current design (RTC not required)

---

### 3.3 Reset and Boot Pins

| Pin # | Name | Function | Connection |
|-------|------|----------|------------|
| 7 | NRST | Reset Input | Pull-up 10kΩ to VDD, capacitor 100nF to GND, reset button |
| 44 | BOOT0 | Boot Mode | Tied to GND (boot from flash), or pull-up for bootloader |
| 20 | BOOT1 (PB2) | Boot Mode | Tied to GND |

**Boot Mode Selection:**

| BOOT0 | BOOT1 | Boot Mode |
|-------|-------|-----------|
| 0 | X | Main Flash (0x08000000) - **Normal Operation** |
| 1 | 0 | System Memory (0x1FFFF000) - Bootloader |
| 1 | 1 | Embedded SRAM (0x20000000) - Debug |

**SLCam Configuration:** BOOT0 = GND, BOOT1 = GND → Boot from flash

---

### 3.4 Programming/Debug Pins (SWD)

| Pin # | Name | Function | Connector Pin |
|-------|------|----------|---------------|
| 34 | SWDIO (PA13) | Serial Wire Debug I/O | J4-1 |
| 37 | SWCLK (PA14) | Serial Wire Clock | J4-2 |
| 7 | NRST | Reset (optional) | J4-4 |
| - | GND | Ground | J4-3 |

**Connector J4:** 4-pin angled male header (0.1" pitch)

**Compatible Debuggers:**
- ST-Link V2/V3
- J-Link
- Black Magic Probe

**Note:** JTAG is disabled by default. Use SWD for programming and debugging.

---

### 3.5 UART Pins

#### UART1 (Debug/Telemetry)

| Pin # | GPIO | Signal | Mode | Direction | Speed |
|-------|------|--------|------|-----------|-------|
| 30 | PA9 | TX | Alternate Function Push-Pull | Output | 50 MHz |
| 31 | PA10 | RX | Input Pull-Up | Input | - |

**Configuration Code:**

```c
gpio_set_mode(GPIOA, GPIO_MODE_OUTPUT_50_MHZ,
              GPIO_CNF_OUTPUT_ALTFN_PUSHPULL, GPIO9);
gpio_set_mode(GPIOA, GPIO_MODE_INPUT,
              GPIO_CNF_INPUT_PULL_UPDOWN, GPIO10);
gpio_set(GPIOA, GPIO10);  // Enable pull-up on RX
```

**External Connection:** J2 connector (PicoBlade 3-pin)

#### UART2-5 (Reserved)

| UART | TX Pin | RX Pin | Status |
|------|--------|--------|--------|
| UART2 | PA2 | PA3 | Available |
| UART3 | PB10 | PB11 | Available (conflicts with I2C2) |
| UART4 | PC10 | PC11 | Not available (PC10/11 not on LQFP48) |
| UART5 | PC12 | PD2 | Not available |

---

### 3.6 CAN Pins

| Pin # | GPIO | Signal | Mode | Direction | Speed |
|-------|------|--------|------|-----------|-------|
| 32 | PA11 | CAN_RX | Input Pull-Up | Input | - |
| 33 | PA12 | CAN_TX | Alternate Function Push-Pull | Output | 50 MHz |

**Configuration Code:**

```c
gpio_set_mode(GPIOA, GPIO_MODE_INPUT,
              GPIO_CNF_INPUT_PULL_UPDOWN, GPIO11);
gpio_set(GPIOA, GPIO11);  // Enable pull-up on RX

gpio_set_mode(GPIOA, GPIO_MODE_OUTPUT_50_MHZ,
              GPIO_CNF_OUTPUT_ALTFN_PUSHPULL, GPIO12);
```

**External Connection:**
- J3 connector (PicoBlade 3-pin)
- TCAN330G transceiver (CANH, CANL)

---

### 3.7 I2C Pins

#### I2C1 (Camera Configuration)

| Pin # | GPIO | Signal | Mode | Direction | Speed |
|-------|------|--------|------|-----------|-------|
| 42 | PB6 | SCL | Alternate Function Open-Drain | Output | 50 MHz |
| 43 | PB7 | SDA | Alternate Function Open-Drain | I/O | 50 MHz |

**Configuration Code:**

```c
gpio_set_mode(GPIOB, GPIO_MODE_OUTPUT_50_MHZ,
              GPIO_CNF_OUTPUT_ALTFN_OPENDRAIN, GPIO6);
gpio_set_mode(GPIOB, GPIO_MODE_OUTPUT_50_MHZ,
              GPIO_CNF_OUTPUT_ALTFN_OPENDRAIN, GPIO7);
```

**External Pull-ups:** 4.7kΩ to 3.3V (on SCL and SDA)

#### I2C2 (Reserved)

| Pin # | GPIO | Signal | Status |
|-------|------|--------|--------|
| 21 | PB10 | SCL | Available (conflicts with UART3) |
| 22 | PB11 | SDA | Available (conflicts with UART3) |

---

### 3.8 SPI Pins

#### SPI1 (OV2640 Camera)

| Pin # | GPIO | Signal | Mode | Direction | Speed |
|-------|------|--------|------|-----------|-------|
| 14 | PA4 | NSS (CS) | Output Push-Pull | Output | 50 MHz |
| 15 | PA5 | SCK | Alternate Function Push-Pull | Output | 50 MHz |
| 16 | PA6 | MISO | Input Floating | Input | - |
| 17 | PA7 | MOSI | Alternate Function Push-Pull | Output | 50 MHz |

**Configuration Code:**

```c
gpio_set_mode(GPIOA, GPIO_MODE_OUTPUT_50_MHZ,
              GPIO_CNF_OUTPUT_PUSHPULL, GPIO4);        // CS
gpio_set_mode(GPIOA, GPIO_MODE_OUTPUT_50_MHZ,
              GPIO_CNF_OUTPUT_ALTFN_PUSHPULL, GPIO5);  // SCK
gpio_set_mode(GPIOA, GPIO_MODE_INPUT,
              GPIO_CNF_INPUT_FLOAT, GPIO6);             // MISO
gpio_set_mode(GPIOA, GPIO_MODE_OUTPUT_50_MHZ,
              GPIO_CNF_OUTPUT_ALTFN_PUSHPULL, GPIO7);  // MOSI
gpio_set(GPIOA, GPIO4);  // CS high (inactive)
```

#### SPI2 (W25Q128 Flash Memory)

| Pin # | GPIO | Signal | Mode | Direction | Speed |
|-------|------|--------|------|-----------|-------|
| 25 | PB12 | NSS (CS) | Output Push-Pull | Output | 50 MHz |
| 26 | PB13 | SCK | Alternate Function Push-Pull | Output | 50 MHz |
| 27 | PB14 | MISO | Input Floating | Input | - |
| 28 | PB15 | MOSI | Alternate Function Push-Pull | Output | 50 MHz |

**Configuration Code:**

```c
gpio_set_mode(GPIOB, GPIO_MODE_OUTPUT_50_MHZ,
              GPIO_CNF_OUTPUT_PUSHPULL, GPIO12);       // CS
gpio_set_mode(GPIOB, GPIO_MODE_OUTPUT_50_MHZ,
              GPIO_CNF_OUTPUT_ALTFN_PUSHPULL, GPIO13); // SCK
gpio_set_mode(GPIOB, GPIO_MODE_INPUT,
              GPIO_CNF_INPUT_FLOAT, GPIO14);           // MISO
gpio_set_mode(GPIOB, GPIO_MODE_OUTPUT_50_MHZ,
              GPIO_CNF_OUTPUT_ALTFN_PUSHPULL, GPIO15); // MOSI
gpio_set(GPIOB, GPIO12);  // CS high (inactive)
```

---

### 3.9 ADC Pins

**Available ADC Channels:**

| Pin # | GPIO | ADC Channel | Status |
|-------|------|-------------|--------|
| 10 | PA0 | ADC12_IN0 | Available (future: temperature sensor) |
| 11 | PA1 | ADC12_IN1 | Available (future: voltage monitor) |
| 12 | PA2 | ADC12_IN2 | Available (used by UART2) |
| 13 | PA3 | ADC12_IN3 | Available (used by UART2) |
| 14 | PA4 | ADC12_IN4 | Used by SPI1 CS |
| 15 | PA5 | ADC12_IN5 | Used by SPI1 SCK |
| 16 | PA6 | ADC12_IN6 | Used by SPI1 MISO |
| 17 | PA7 | ADC12_IN7 | Used by SPI1 MOSI |
| 18 | PB0 | ADC12_IN8 | Available |
| 19 | PB1 | ADC12_IN9 | Available |

**Future Use:** Temperature, voltage, and current monitoring

---

### 3.10 GPIO Pins (General Purpose)

**Available GPIO Pins:**

| GPIO | Status | Suggested Use |
|------|--------|---------------|
| PA0 | Available | Temperature sensor (ADC) |
| PA1 | Available | Voltage monitor (ADC) |
| PA2 | Reserved | UART2 TX |
| PA3 | Reserved | UART2 RX |
| PA8 | Available | Clock output (MCO) |
| PA15 | Available | General purpose |
| PB0 | Available | General purpose |
| PB1 | Available | General purpose |
| PB3 | Available | General purpose |
| PB4 | Available | General purpose |
| PB5 | Available | General purpose |
| PB8 | Available | General purpose |
| PB9 | Available | General purpose |

**Total Available GPIO:** 13 pins

---

## 4. External Connectors

### 4.1 J1: SPI/Power Connector (PicoBlade 6-pin)

| Pin | Signal | GPIO | Direction | Voltage |
|-----|--------|------|-----------|---------|
| 1 | MOSI | - | Output | 3.3V logic |
| 2 | MISO | - | Input | 3.3V logic |
| 3 | SCK | - | Output | 3.3V logic |
| 4 | NSS_IMG | - | Output | 3.3V logic |
| 5 | VCC | - | Power | 3.3V |
| 6 | GND | - | Ground | 0V |

**Part Number:** Molex 53261-0671

**Purpose:** External SPI device (future expansion)

---

### 4.2 J2: UART Debug Connector (PicoBlade 3-pin)

| Pin | Signal | GPIO | Direction | Voltage |
|-----|--------|------|-----------|---------|
| 1 | TX | PA9 | Output | 3.3V logic |
| 2 | RX | PA10 | Input | 3.3V logic |
| 3 | GND | - | Ground | 0V |

**Part Number:** Molex 53261-0371

**Purpose:** Debug console and telemetry

---

### 4.3 J3: CAN Connector (PicoBlade 3-pin)

| Pin | Signal | Direction | Voltage |
|-----|--------|-----------|---------|
| 1 | CANH | Differential | ±12V (CAN levels) |
| 2 | CANL | Differential | ±12V (CAN levels) |
| 3 | GND | Ground | 0V |

**Part Number:** Molex 53261-0371

**Purpose:** Spacecraft CAN bus

---

### 4.4 J4: JTAG/SWD Programming (4-pin Angled Header)

| Pin | Signal | GPIO | Direction |
|-----|--------|------|-----------|
| 1 | SWDIO | PA13 | I/O |
| 2 | SWCLK | PA14 | Input |
| 3 | GND | - | Ground |
| 4 | NRST | - | Reset |

**Part Number:** Standard 0.1" pitch male header

**Purpose:** Firmware programming and debugging

---

### 4.5 J5: Image Sensor Module (8-pin Straight Header)

| Pin | Signal | GPIO | Function |
|-----|--------|------|----------|
| 1 | 3V3 | - | Power |
| 2 | GND | - | Ground |
| 3 | SPI_CS | PA4 | SPI1 Chip Select |
| 4 | SPI_MOSI | PA7 | SPI1 Master Out |
| 5 | SPI_MISO | PA6 | SPI1 Master In |
| 6 | SPI_SCK | PA5 | SPI1 Clock |
| 7 | I2C_SDA | PB7 | I2C1 Data |
| 8 | I2C_SCL | PB6 | I2C1 Clock |

**Part Number:** Standard 0.1" pitch male header

**Purpose:** Arducam Mini 2MP Plus connection

---

## 5. GPIO Configuration Examples

### 5.1 Output Pin (LED)

```c
// Enable clock
rcc_periph_clock_enable(RCC_GPIOC);

// Configure as output (2 MHz, push-pull)
gpio_set_mode(GPIOC, GPIO_MODE_OUTPUT_2_MHZ,
              GPIO_CNF_OUTPUT_PUSHPULL, GPIO13);

// Set pin high
gpio_set(GPIOC, GPIO13);

// Set pin low
gpio_clear(GPIOC, GPIO13);

// Toggle pin
gpio_toggle(GPIOC, GPIO13);
```

---

### 5.2 Input Pin (Button with Pull-Up)

```c
// Enable clock
rcc_periph_clock_enable(RCC_GPIOA);

// Configure as input with pull-up
gpio_set_mode(GPIOA, GPIO_MODE_INPUT,
              GPIO_CNF_INPUT_PULL_UPDOWN, GPIO0);
gpio_set(GPIOA, GPIO0);  // Enable pull-up

// Read pin state
uint16_t state = gpio_get(GPIOA, GPIO0);
if (state) {
    // Button not pressed (pulled high)
} else {
    // Button pressed (pulled low)
}
```

---

### 5.3 Alternate Function (UART TX)

```c
// Enable clocks
rcc_periph_clock_enable(RCC_GPIOA);
rcc_periph_clock_enable(RCC_USART1);

// Configure PA9 as USART1 TX (alternate function)
gpio_set_mode(GPIOA, GPIO_MODE_OUTPUT_50_MHZ,
              GPIO_CNF_OUTPUT_ALTFN_PUSHPULL, GPIO9);

// USART peripheral now controls this pin
```

---

### 5.4 Open-Drain Output (I2C)

```c
// Enable clocks
rcc_periph_clock_enable(RCC_GPIOB);

// Configure PB6 as I2C SCL (alternate function open-drain)
gpio_set_mode(GPIOB, GPIO_MODE_OUTPUT_50_MHZ,
              GPIO_CNF_OUTPUT_ALTFN_OPENDRAIN, GPIO6);

// External pull-up resistor required (4.7kΩ)
```

---

## 6. Electrical Specifications

### 6.1 GPIO Characteristics

| Parameter | Min | Typ | Max | Unit |
|-----------|-----|-----|-----|------|
| VIL (Input Low) | -0.3 | - | 0.28 × VDD | V |
| VIH (Input High) | 0.41 × VDD | - | VDD + 0.3 | V |
| VOL (Output Low) | - | - | 0.4 | V |
| VOH (Output High) | VDD - 0.4 | - | VDD | V |
| Output Current (standard) | - | - | 25 | mA |
| Output Current (PC13-PC15) | - | - | 2 | mA |
| Input Leakage Current | - | - | ±1 | μA |

---

### 6.2 Speed Modes

| Speed Mode | Max Frequency | Rise/Fall Time | Current Consumption |
|------------|---------------|----------------|---------------------|
| 2 MHz | 2 MHz | > 125 ns | Low |
| 10 MHz | 10 MHz | 40-120 ns | Medium |
| 50 MHz | 50 MHz | 10-25 ns | High |

**Recommendation:**
- Use 2 MHz for LEDs and low-speed signals
- Use 50 MHz for communication interfaces (UART, SPI, CAN)

---

### 6.3 Drive Strength

**Standard GPIO (PA0-PA15, PB0-PB15):**
- Source current: 25 mA max per pin
- Sink current: 25 mA max per pin
- Total: 120 mA max per port (GPIOA, GPIOB)

**PC13-PC15 (Low-Power Pins):**
- Source current: 2 mA max
- Sink current: 2 mA max
- Use only for low-current signals (LED with series resistor OK)

---

## 7. Pin Availability Summary

| Port | Total Pins | Allocated | Available | Utilization |
|------|------------|-----------|-----------|-------------|
| GPIOA | 16 | 6 | 10 | 37.5% |
| GPIOB | 16 | 6 | 10 | 37.5% |
| GPIOC | 3 | 1 | 2 | 33.3% |
| GPIOD | 2 | 2 | 0 | 100% |
| GPIOE | 0 | 0 | 0 | N/A |
| **Total** | **37** | **15** | **22** | **40.5%** |

**Conclusion:** SLCam has ample GPIO available for future expansion (22 pins = 59.5% remaining).

---

## 8. Pin Conflict Matrix

| Function | Pins | Conflicts With |
|----------|------|----------------|
| UART1 | PA9, PA10 | None |
| UART2 | PA2, PA3 | ADC2, ADC3 |
| UART3 | PB10, PB11 | I2C2 |
| I2C1 | PB6, PB7 | None |
| I2C2 | PB10, PB11 | UART3 |
| SPI1 | PA4-PA7 | ADC4-ADC7 |
| SPI2 | PB12-PB15 | None |
| CAN1 | PA11, PA12 | USB (not used) |
| ADC0-ADC1 | PA0, PA1 | None |
| SWD | PA13, PA14 | JTAG (can disable JTAG to free pins) |

---

**Document Version:** 1.0
**Last Updated:** 2025-11-18
**Author:** SLCam Development Team
