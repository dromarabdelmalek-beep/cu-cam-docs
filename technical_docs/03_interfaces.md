# SLCam Communication Interfaces

## Overview

This document provides detailed specifications for all communication interfaces used in the SLCam system, including UART, CAN, I2C, and SPI. It covers hardware configuration, software drivers, protocols, and integration guidelines.

**Version:** 0.2.9
**Target Platform:** STM32F103C8T6

---

## 1. Interface Summary

| Interface | Protocol | Speed | Pins | Status | Purpose |
|-----------|----------|-------|------|--------|---------|
| UART1 | Asynchronous Serial | 115200 bps | PA9, PA10 | Complete | Debug/Telemetry |
| UART2-5 | Asynchronous Serial | Configurable | TBD | Stub | Reserved |
| CAN1 | Controller Area Network | 500 kbps | PA11, PA12 | Partial | Spacecraft Bus |
| I2C (3 ports) | Inter-Integrated Circuit | 100/400 kHz | TBD | Stub | Sensor Config |
| SPI1 | Serial Peripheral Interface | 18 MHz | TBD | Partial | Camera Sensor |
| SPI2 | Serial Peripheral Interface | 18 MHz | TBD | Partial | Flash Memory |

---

## 2. UART Interface

### 2.1 Overview

**Purpose:** Serial communication for debugging, logging, and ground station telemetry.

**Standard:** RS-232 compatible (3.3V logic levels)

**Driver Location:** `/firmware/drivers/uart/uart.c`

---

### 2.2 Hardware Configuration

#### UART1 (Fully Implemented)

| Parameter | Value | Notes |
|-----------|-------|-------|
| **Peripheral** | USART1 | APB2 bus (72 MHz) |
| **TX Pin** | PA9 (GPIO9 on GPIOA) | Alternate function push-pull, 50 MHz |
| **RX Pin** | PA10 (GPIO10 on GPIOA) | Input with pull-up |
| **Baud Rate** | 115200 bps (default) | Configurable |
| **Data Bits** | 8 | Configurable (8 or 9) |
| **Parity** | None | Configurable (None, Odd, Even) |
| **Stop Bits** | 1 | Configurable (0.5, 1, 1.5, 2) |
| **Flow Control** | None | Hardware RTS/CTS supported but not used |

**Pin Configuration Code:**

```c
// Enable clocks
rcc_periph_clock_enable(RCC_GPIOA);
rcc_periph_clock_enable(RCC_USART1);

// Configure TX pin (PA9)
gpio_set_mode(GPIOA, GPIO_MODE_OUTPUT_50_MHZ,
              GPIO_CNF_OUTPUT_ALTFN_PUSHPULL, GPIO9);

// Configure RX pin (PA10)
gpio_set_mode(GPIOA, GPIO_MODE_INPUT,
              GPIO_CNF_INPUT_PULL_UPDOWN, GPIO10);
gpio_set(GPIOA, GPIO10);  // Enable pull-up
```

---

### 2.3 Software Driver API

**Header File:** `/firmware/drivers/uart/uart.h`

#### Data Types

```c
typedef enum {
    UART_PORT_1 = 0,
    UART_PORT_2,
    UART_PORT_3,
    UART_PORT_4,
    UART_PORT_5
} uart_port_t;

typedef struct {
    uint32_t baudrate;           // 9600, 19200, 38400, 57600, 115200, etc.
    uint32_t data_bits;          // UART_DATA_8BITS or UART_DATA_9BITS
    uint32_t stop_bits;          // UART_STOPBITS_1, _2, etc.
    uint32_t parity;             // UART_PARITY_NONE, UART_PARITY_ODD, UART_PARITY_EVEN
    uint32_t flow_control;       // UART_FLOWCONTROL_NONE, _RTS, _CTS, _RTS_CTS
    uint32_t mode;               // UART_MODE_TX, UART_MODE_RX, UART_MODE_TX_RX
} uart_config_t;
```

#### API Functions

```c
/**
 * @brief Initialize UART port with configuration
 * @param port UART port number (UART_PORT_1 to UART_PORT_5)
 * @param config Configuration structure
 * @return 0 on success, -1 on error
 */
int8_t uart_init(uart_port_t port, uart_config_t config);

/**
 * @brief Write data to UART (blocking)
 * @param port UART port number
 * @param data Pointer to data buffer
 * @param size Number of bytes to write
 * @return Number of bytes written, or -1 on error
 */
int uart_write(uart_port_t port, uint8_t *data, uint16_t size);

/**
 * @brief Read data from UART (non-blocking)
 * @param port UART port number
 * @param data Pointer to receive buffer
 * @param size Maximum number of bytes to read
 * @return Number of bytes read, or -1 on error
 */
int uart_read(uart_port_t port, uint8_t *data, uint16_t size);

/**
 * @brief Get number of bytes available in RX buffer
 * @param port UART port number
 * @return Number of bytes available to read
 */
uint16_t uart_bytes_available(uart_port_t port);

/**
 * @brief Flush RX buffer
 * @param port UART port number
 */
void uart_flush(uart_port_t port);
```

---

### 2.4 Usage Example

```c
#include "drivers/uart/uart.h"

void example_uart_usage(void)
{
    // Configuration
    uart_config_t config = {
        .baudrate = 115200,
        .data_bits = UART_DATA_8BITS,
        .stop_bits = UART_STOPBITS_1,
        .parity = UART_PARITY_NONE,
        .flow_control = UART_FLOWCONTROL_NONE,
        .mode = UART_MODE_TX_RX
    };

    // Initialize UART1
    uart_init(UART_PORT_1, config);

    // Send data
    const char *msg = "Hello, World!\r\n";
    uart_write(UART_PORT_1, (uint8_t *)msg, strlen(msg));

    // Check for received data
    if (uart_bytes_available(UART_PORT_1) > 0) {
        uint8_t rx_buffer[64];
        int bytes_read = uart_read(UART_PORT_1, rx_buffer, sizeof(rx_buffer));

        // Process received data
        sys_log_print_log("Received %d bytes", bytes_read);
    }
}
```

---

### 2.5 Interrupt-Driven RX

**UART1 uses interrupt-driven reception with a circular buffer:**

**Buffer Size:** 256 bytes (defined in `uart.c`)

**ISR Handler:**

```c
void usart1_isr(void)
{
    // Check if data is available
    if (usart_get_flag(USART1, USART_SR_RXNE)) {
        // Read data (clears RXNE flag)
        uint8_t data = usart_recv(USART1);

        // Store in circular buffer
        rx_buffer[rx_write_index] = data;
        rx_write_index = (rx_write_index + 1) % RX_BUFFER_SIZE;

        // Check for buffer overflow
        if (rx_write_index == rx_read_index) {
            // Overflow! Oldest data lost
            rx_read_index = (rx_read_index + 1) % RX_BUFFER_SIZE;
        }
    }
}
```

**Critical Section Protection:**

```c
int uart_read(uart_port_t port, uint8_t *data, uint16_t size)
{
    taskENTER_CRITICAL();  // Disable interrupts

    uint16_t bytes_read = 0;
    while (rx_read_index != rx_write_index && bytes_read < size) {
        data[bytes_read++] = rx_buffer[rx_read_index];
        rx_read_index = (rx_read_index + 1) % RX_BUFFER_SIZE;
    }

    taskEXIT_CRITICAL();  // Re-enable interrupts
    return bytes_read;
}
```

---

### 2.6 Baud Rate Calculation

**Formula:**

```
USART_BRR = (APB_Clock) / (16 × Baud_Rate)
```

**For UART1 on APB2 (72 MHz) @ 115200 baud:**

```
USART_BRR = 72,000,000 / (16 × 115,200) = 39.0625
USART_BRR = 39 (integer part) + 0.0625 × 16 (fractional part)
USART_BRR = 39 + 1 = 0x0027

Actual Baud Rate = 72,000,000 / (16 × 39) = 115,385 baud
Error = (115,385 - 115,200) / 115,200 = 0.16% (acceptable)
```

**libopencm3 handles this calculation automatically:**

```c
usart_set_baudrate(USART1, 115200);
```

---

### 2.7 External Connector (J2)

**Connector Type:** PicoBlade 3-pin (Molex)

| Pin | Signal | Direction | Description |
|-----|--------|-----------|-------------|
| 1 | TX | Output | UART1 transmit (PA9) |
| 2 | RX | Input | UART1 receive (PA10) |
| 3 | GND | - | Ground reference |

**Voltage Levels:** 3.3V CMOS logic

**Warning:** Do NOT connect 5V TTL devices directly. Use a level shifter if needed.

---

## 3. CAN Interface

### 3.1 Overview

**Purpose:** Primary spacecraft onboard data bus for command/telemetry exchange.

**Standard:** CAN 2.0B (11-bit standard identifier)

**Protocol:** CubeSat Space Protocol (CSP) compatible

**Driver Location:** `/firmware/drivers/can/can.c`

---

### 3.2 Hardware Configuration

| Parameter | Value | Notes |
|-----------|-------|-------|
| **Peripheral** | CAN1 | APB1 bus (36 MHz) |
| **RX Pin** | PA11 (GPIO11 on GPIOA) | Input with pull-up |
| **TX Pin** | PA12 (GPIO12 on GPIOA) | Alternate function push-pull, 50 MHz |
| **Transceiver** | TCAN330GD | Texas Instruments high-speed CAN FD |
| **Bit Rate** | 500 kbps | Standard for CubeSat applications |
| **Termination** | 120Ω (if end node) | External to PCB |

**Transceiver Specifications:**

| Parameter | Value |
|-----------|-------|
| Supply Voltage | 3.0 - 3.6V |
| Max Data Rate | 5 Mbps (CAN FD capable) |
| Bus Fault Protection | ±58V transient |
| ESD Protection | ±8 kV (HBM) |
| Standby Current | < 10 μA |

**Pin Configuration Code:**

```c
// Enable clocks
rcc_periph_clock_enable(RCC_GPIOA);
rcc_periph_clock_enable(RCC_AFIO);
rcc_periph_clock_enable(RCC_CAN1);

// Configure CAN RX pin (PA11)
gpio_set_mode(GPIOA, GPIO_MODE_INPUT,
              GPIO_CNF_INPUT_PULL_UPDOWN, GPIO11);
gpio_set(GPIOA, GPIO11);  // Pull-up

// Configure CAN TX pin (PA12)
gpio_set_mode(GPIOA, GPIO_MODE_OUTPUT_50_MHZ,
              GPIO_CNF_OUTPUT_ALTFN_PUSHPULL, GPIO12);
```

---

### 3.3 Bit Timing Configuration

**Target Bit Rate:** 500 kbps

**APB1 Clock:** 36 MHz (72 MHz / 2)

**Bit Timing Parameters:**

| Parameter | Value | Formula |
|-----------|-------|---------|
| Prescaler (BRP) | 4 | - |
| Time Quantum (TQ) | 111 ns | (1/36MHz) × 4 |
| Bit Time | 2000 ns | 1 / 500 kbps |
| TQ per Bit | 18 | 2000 ns / 111 ns |
| SYNC_SEG | 1 TQ | Fixed |
| PROP_SEG + BS1 | 13 TQ | Programmable |
| BS2 | 4 TQ | Programmable |
| Sample Point | 77.8% | (1 + 13) / 18 |

**Configuration Code:**

```c
can_init(CAN1,
         false,  // Time-triggered communication mode (TTCM) disabled
         true,   // Automatic bus-off management enabled
         false,  // Automatic wakeup mode disabled
         false,  // No automatic retransmission disabled (ARD)
         false,  // Receive FIFO locked mode disabled
         false,  // Transmit FIFO priority disabled
         CAN_BTR_SJW_1TQ,   // Synchronization jump width = 1 TQ
         CAN_BTR_TS1_13TQ,  // Time segment 1 = 13 TQ
         CAN_BTR_TS2_4TQ,   // Time segment 2 = 4 TQ
         4,                 // Prescaler = 4
         false,             // Loopback disabled
         false);            // Silent mode disabled
```

---

### 3.4 Software Driver API

**Header File:** `/firmware/drivers/can/can.h`

#### Data Types

```c
typedef enum {
    CAN_PORT_1 = 0
} can_port_t;

typedef struct {
    uint32_t bitrate;            // 125000, 250000, 500000, 1000000
    bool loopback;               // Loopback mode for testing
    bool silent;                 // Silent mode (listen only)
} can_config_t;

typedef struct {
    uint16_t id;                 // 11-bit identifier (0-0x7FF)
    uint8_t data[8];             // Payload (0-8 bytes)
    uint8_t dlc;                 // Data length code (0-8)
    bool rtr;                    // Remote transmission request
    bool ext;                    // Extended ID (29-bit) - not used
    uint32_t timestamp;          // RX timestamp (FreeRTOS ticks)
} can_message_t;
```

#### API Functions

```c
/**
 * @brief Initialize CAN port
 * @param port CAN port number (CAN_PORT_1)
 * @param config Configuration structure
 * @return 0 on success, -1 on error
 */
int8_t can_init(can_port_t port, can_config_t config);

/**
 * @brief Send CAN message
 * @param port CAN port number
 * @param msg Pointer to message structure
 * @return 0 on success, -1 on error (mailbox full, bus off, etc.)
 */
int8_t can_send(can_port_t port, can_message_t *msg);

/**
 * @brief Receive CAN message (non-blocking)
 * @param port CAN port number
 * @param msg Pointer to message structure to fill
 * @return 0 on success, -1 if no message available
 */
int8_t can_receive(can_port_t port, can_message_t *msg);

/**
 * @brief Set message filter
 * @param port CAN port number
 * @param id CAN identifier to match
 * @param mask Bit mask (0 = don't care, 1 = must match)
 * @return 0 on success, -1 on error
 */
int8_t can_set_filter(can_port_t port, uint16_t id, uint16_t mask);
```

---

### 3.5 Message Filtering

**CAN1 has 14 filter banks (28 filters total for single CAN controller).**

**Filter Configuration Example:**

```c
// Accept only messages with ID 0x100-0x10F (commands to SLCam)
can_filter_id_mask_32bit_init(
    0,              // Filter bank 0
    0x100 << 21,    // ID = 0x100 (shifted to CAN register format)
    0x7F0 << 21,    // Mask = 0x7F0 (match upper 7 bits)
    0,              // FIFO 0
    true            // Enable filter
);

// This will accept: 0x100, 0x101, ..., 0x10F
// Reject: 0x0FF, 0x110, 0x200, etc.
```

**Default Configuration (Accept All):**

```c
can_filter_id_mask_32bit_init(0, 0, 0, 0, true);
// Mask = 0 → all bits are "don't care" → accept all messages
```

---

### 3.6 Usage Example

```c
#include "drivers/can/can.h"

void example_can_usage(void)
{
    // Initialize CAN
    can_config_t config = {
        .bitrate = 500000,
        .loopback = false,
        .silent = false
    };
    can_init(CAN_PORT_1, config);

    // Set filter to accept commands (0x100-0x10F)
    can_set_filter(CAN_PORT_1, 0x100, 0x7F0);

    // Send telemetry message
    can_message_t tx_msg = {
        .id = 0x120,
        .dlc = 8,
        .rtr = false,
        .ext = false
    };
    tx_msg.data[0] = 0xAA;  // Status byte
    tx_msg.data[1] = 42;    // Temperature
    // ... fill remaining bytes
    can_send(CAN_PORT_1, &tx_msg);

    // Check for received messages
    can_message_t rx_msg;
    if (can_receive(CAN_PORT_1, &rx_msg) == 0) {
        sys_log_print_log("CAN RX: ID=0x%03X, DLC=%d", rx_msg.id, rx_msg.dlc);

        // Parse command
        if (rx_msg.id == 0x100) {
            // Process command in rx_msg.data[]
        }
    }
}
```

---

### 3.7 Interrupt Handling

**RX FIFO0 Interrupt:**

```c
void usb_lp_can_rx0_isr(void)
{
    can_message_t msg;

    // Check if message is pending in FIFO0
    if (can_receive(CAN1, 0, false, &msg) != -2) {
        // Message received successfully
        msg.timestamp = xTaskGetTickCountFromISR();

        // Send to command queue
        BaseType_t xHigherPriorityTaskWoken = pdFALSE;
        xQueueSendFromISR(can_rx_queue, &msg, &xHigherPriorityTaskWoken);
        portYIELD_FROM_ISR(xHigherPriorityTaskWoken);
    }
}
```

**Enable Interrupt:**

```c
nvic_enable_irq(NVIC_USB_LP_CAN_RX0_IRQ);
nvic_set_priority(NVIC_USB_LP_CAN_RX0_IRQ, 0xC0);  // Low priority
can_enable_irq(CAN1, CAN_IER_FMPIE0);  // FIFO0 message pending interrupt
```

---

### 3.8 CAN Message Protocol (SLCam Specific)

**ID Allocation:**

| ID Range | Direction | Purpose |
|----------|-----------|---------|
| 0x100-0x10F | → SLCam | Commands |
| 0x110-0x11F | SLCam → | Command responses |
| 0x120-0x12F | SLCam → | Telemetry data |
| 0x130-0x13F | SLCam → | Image metadata |
| 0x140-0x1FF | SLCam → | Image data packets |

**Command Message Format (ID 0x100):**

| Byte | Field | Description |
|------|-------|-------------|
| 0 | Command ID | 0x01 = Capture Image, 0x02 = Download Image, etc. |
| 1 | Parameter 1 | Resolution, image ID, etc. |
| 2 | Parameter 2 | Format, chunk number, etc. |
| 3-7 | Reserved | Future use |

**Response Message Format (ID 0x110):**

| Byte | Field | Description |
|------|-------|-------------|
| 0 | Command ID | Echo of command ID |
| 1 | Status | 0x00 = Success, 0x01 = Error, etc. |
| 2-7 | Data | Return values, error codes, etc. |

---

### 3.9 External Connector (J3)

**Connector Type:** PicoBlade 3-pin (Molex)

| Pin | Signal | Description |
|-----|--------|-------------|
| 1 | CANH | CAN High (differential) |
| 2 | CANL | CAN Low (differential) |
| 3 | GND | Ground reference |

**Termination:** 120Ω resistor required if SLCam is an end node on the bus.

---

## 4. I2C Interface

### 4.1 Overview

**Purpose:** Low-speed sensor configuration and peripheral control.

**Standard:** I2C (Inter-Integrated Circuit), Phillips/NXP

**Driver Location:** `/firmware/drivers/i2c/i2c.c`

**Status:** Stub implementation (API defined, hardware access not complete)

---

### 4.2 Hardware Configuration

**STM32F103C8T6 has 2 I2C peripherals:**

| Peripheral | APB Bus | Max Speed | Pins | Status |
|------------|---------|-----------|------|--------|
| I2C1 | APB1 (36 MHz) | 400 kHz | PB6 (SCL), PB7 (SDA) | Stub |
| I2C2 | APB1 (36 MHz) | 400 kHz | PB10 (SCL), PB11 (SDA) | Stub |

**Pin Configuration:**

```c
// I2C1 configuration
rcc_periph_clock_enable(RCC_GPIOB);
rcc_periph_clock_enable(RCC_I2C1);
rcc_periph_clock_enable(RCC_AFIO);

// SCL (PB6) - Alternate function open-drain
gpio_set_mode(GPIOB, GPIO_MODE_OUTPUT_50_MHZ,
              GPIO_CNF_OUTPUT_ALTFN_OPENDRAIN, GPIO6);

// SDA (PB7) - Alternate function open-drain
gpio_set_mode(GPIOB, GPIO_MODE_OUTPUT_50_MHZ,
              GPIO_CNF_OUTPUT_ALTFN_OPENDRAIN, GPIO7);

// Initialize I2C peripheral
i2c_peripheral_enable(I2C1);
i2c_set_standard_mode(I2C1);  // 100 kHz
i2c_set_clock_frequency(I2C1, 36);  // APB1 = 36 MHz
i2c_set_ccr(I2C1, 180);  // For 100 kHz: 36MHz / (100kHz × 2)
i2c_set_trise(I2C1, 37);  // Max rise time: 1000ns / (1/36MHz) + 1
```

---

### 4.3 Software Driver API

**Header File:** `/firmware/drivers/i2c/i2c.h`

#### Data Types

```c
typedef enum {
    I2C_PORT_0 = 0,  // I2C1
    I2C_PORT_1,      // I2C2
    I2C_PORT_2       // Reserved/future
} i2c_port_t;

typedef struct {
    uint32_t speed;              // 100000 (standard) or 400000 (fast)
    uint16_t timeout;            // Bus timeout in cycles (default 10000)
} i2c_config_t;
```

#### API Functions

```c
/**
 * @brief Initialize I2C port
 * @param port I2C port number
 * @param config Configuration structure
 * @return 0 on success, -1 on error
 */
int8_t i2c_init(i2c_port_t port, i2c_config_t config);

/**
 * @brief Write data to I2C slave device
 * @param port I2C port number
 * @param slave_addr 7-bit slave address
 * @param data Pointer to data buffer
 * @param size Number of bytes to write
 * @return 0 on success, -1 on error
 */
int8_t i2c_write(i2c_port_t port, uint8_t slave_addr,
                 uint8_t *data, uint16_t size);

/**
 * @brief Read data from I2C slave device
 * @param port I2C port number
 * @param slave_addr 7-bit slave address
 * @param data Pointer to receive buffer
 * @param size Number of bytes to read
 * @return 0 on success, -1 on error
 */
int8_t i2c_read(i2c_port_t port, uint8_t slave_addr,
                uint8_t *data, uint16_t size);

/**
 * @brief Write then read (common for register access)
 * @param port I2C port number
 * @param slave_addr 7-bit slave address
 * @param wr_data Pointer to write data (register address)
 * @param wr_size Number of bytes to write
 * @param rd_data Pointer to read buffer
 * @param rd_size Number of bytes to read
 * @return 0 on success, -1 on error
 */
int8_t i2c_write_read(i2c_port_t port, uint8_t slave_addr,
                      uint8_t *wr_data, uint16_t wr_size,
                      uint8_t *rd_data, uint16_t rd_size);
```

---

### 4.4 OV2640 Camera I2C Interface

**OV2640 I2C Slave Address:** 0x30 (7-bit address)

**Register Access Example:**

```c
// Write to register
uint8_t write_data[2] = {0x12, 0x80};  // Reg 0x12 = 0x80 (reset)
i2c_write(I2C_PORT_0, 0x30, write_data, 2);

// Read from register (write-read sequence)
uint8_t reg_addr = 0x0A;  // Product ID MSB
uint8_t product_id;
i2c_write_read(I2C_PORT_0, 0x30, &reg_addr, 1, &product_id, 1);
sys_log_print_log("OV2640 Product ID: 0x%02X", product_id);
```

---

### 4.5 Timing Characteristics

**Standard Mode (100 kHz):**

| Parameter | Min | Max | Unit |
|-----------|-----|-----|------|
| SCL Frequency | - | 100 | kHz |
| SCL Low Time | 4.7 | - | μs |
| SCL High Time | 4.0 | - | μs |
| SDA Setup Time | 250 | - | ns |
| SDA Hold Time | 0 | - | ns |
| Rise Time | - | 1000 | ns |
| Fall Time | - | 300 | ns |

**Fast Mode (400 kHz):**

| Parameter | Min | Max | Unit |
|-----------|-----|-----|------|
| SCL Frequency | - | 400 | kHz |
| SCL Low Time | 1.3 | - | μs |
| SCL High Time | 0.6 | - | μs |
| SDA Setup Time | 100 | - | ns |
| SDA Hold Time | 0 | 900 | ns |
| Rise Time | - | 300 | ns |
| Fall Time | - | 300 | ns |

---

## 5. SPI Interface

### 5.1 Overview

**Purpose:** High-speed data transfer for camera sensor and flash memory.

**Standard:** SPI (Serial Peripheral Interface), Motorola

**Driver Location:** Integrated in device drivers (OV2640, W25Q128)

---

### 5.2 Hardware Configuration

**STM32F103C8T6 has 2 SPI peripherals:**

| Peripheral | APB Bus | Max Speed | Devices | Status |
|------------|---------|-----------|---------|--------|
| SPI1 | APB2 (72 MHz) | 18 MHz | OV2640 Camera | Partial |
| SPI2 | APB1 (36 MHz) | 18 MHz | W25Q128 Flash | Partial |

**SPI1 Pin Assignment (Camera):**

| Signal | Pin | Mode | Speed |
|--------|-----|------|-------|
| MOSI | PA7 | Alternate function push-pull | 50 MHz |
| MISO | PA6 | Input floating | - |
| SCK | PA5 | Alternate function push-pull | 50 MHz |
| NSS (CS) | PA4 | GPIO output push-pull | 50 MHz |

**SPI2 Pin Assignment (Flash):**

| Signal | Pin | Mode | Speed |
|--------|-----|------|-------|
| MOSI | PB15 | Alternate function push-pull | 50 MHz |
| MISO | PB14 | Input floating | - |
| SCK | PB13 | Alternate function push-pull | 50 MHz |
| NSS (CS) | PB12 | GPIO output push-pull | 50 MHz |

**Pin Configuration Example (SPI2):**

```c
rcc_periph_clock_enable(RCC_GPIOB);
rcc_periph_clock_enable(RCC_SPI2);

// SCK (PB13)
gpio_set_mode(GPIOB, GPIO_MODE_OUTPUT_50_MHZ,
              GPIO_CNF_OUTPUT_ALTFN_PUSHPULL, GPIO13);

// MISO (PB14)
gpio_set_mode(GPIOB, GPIO_MODE_INPUT,
              GPIO_CNF_INPUT_FLOAT, GPIO14);

// MOSI (PB15)
gpio_set_mode(GPIOB, GPIO_MODE_OUTPUT_50_MHZ,
              GPIO_CNF_OUTPUT_ALTFN_PUSHPULL, GPIO15);

// NSS/CS (PB12) - Manual control
gpio_set_mode(GPIOB, GPIO_MODE_OUTPUT_50_MHZ,
              GPIO_CNF_OUTPUT_PUSHPULL, GPIO12);
gpio_set(GPIOB, GPIO12);  // CS high (inactive)
```

---

### 5.3 SPI Configuration

**Mode:** Mode 0 (CPOL=0, CPHA=0)
- Clock idle low
- Data sampled on rising edge
- Data shifted on falling edge

**Configuration Code:**

```c
spi_reset(SPI2);

spi_init_master(SPI2,
                SPI_CR1_BAUDRATE_FPCLK_DIV_2,  // 18 MHz (36 MHz / 2)
                SPI_CR1_CPOL_CLK_TO_0_WHEN_IDLE,
                SPI_CR1_CPHA_CLK_TRANSITION_1,
                SPI_CR1_DFF_8BIT,
                SPI_CR1_MSBFIRST);

spi_enable_software_slave_management(SPI2);
spi_set_nss_high(SPI2);
spi_enable(SPI2);
```

---

### 5.4 W25Q128 Flash SPI Protocol

**Command Set:**

| Command | Opcode | Description | Data |
|---------|--------|-------------|------|
| Write Enable | 0x06 | Enable write operations | None |
| Write Disable | 0x04 | Disable write operations | None |
| Read Status | 0x05 | Read status register | 1 byte RX |
| Read Data | 0x03 | Read data bytes | Address + N bytes RX |
| Fast Read | 0x0B | Fast read (104 MHz) | Address + dummy + N bytes RX |
| Page Program | 0x02 | Write page (256 B max) | Address + 1-256 bytes TX |
| Sector Erase | 0x20 | Erase 4 KB sector | 24-bit address |
| Block Erase (64K) | 0xD8 | Erase 64 KB block | 24-bit address |
| Chip Erase | 0xC7 | Erase entire chip | None |
| Read JEDEC ID | 0x9F | Read manufacturer ID | 3 bytes RX |

**Example: Page Write**

```c
// 1. Write enable
CS_LOW();
spi_xfer(SPI2, 0x06);
CS_HIGH();
delay_us(1);

// 2. Page program command
CS_LOW();
spi_xfer(SPI2, 0x02);                  // Page program opcode
spi_xfer(SPI2, (address >> 16) & 0xFF); // Address byte 2
spi_xfer(SPI2, (address >> 8) & 0xFF);  // Address byte 1
spi_xfer(SPI2, address & 0xFF);         // Address byte 0

// 3. Write data (up to 256 bytes)
for (uint16_t i = 0; i < size; i++) {
    spi_xfer(SPI2, data[i]);
}
CS_HIGH();

// 4. Wait for write completion
while (read_status_register() & 0x01);  // Poll BUSY bit
```

---

### 5.5 OV2640 Camera SPI Protocol

**Note:** OV2640 typically uses I2C for register configuration and a parallel or serial interface for image data. Consult OV2640 datasheet for specific SPI image readout protocol if supported by the module variant.

---

### 5.6 External SPI Connector (J1)

**Connector Type:** PicoBlade 6-pin (Molex)

| Pin | Signal | Direction | Description |
|-----|--------|-----------|-------------|
| 1 | MOSI | Output | Master Out Slave In |
| 2 | MISO | Input | Master In Slave Out |
| 3 | SCK | Output | Serial Clock |
| 4 | NSS | Output | Slave Select (Chip Select) |
| 5 | VCC | Power | 3.3V supply |
| 6 | GND | Ground | Ground reference |

**Purpose:** External device connectivity (future expansion)

---

## 6. JTAG/SWD Programming Interface

### 6.1 Overview

**Purpose:** In-circuit programming and debugging.

**Standard:** JTAG/SWD (Serial Wire Debug)

**Connector:** 4-pin angled male header (J4)

---

### 6.2 Pin Assignment

| Pin | Signal | Description |
|-----|--------|-------------|
| 1 | SWDIO | Serial Wire Debug I/O |
| 2 | SWCLK | Serial Wire Clock |
| 3 | GND | Ground |
| 4 | NRST | Reset (optional) |

**Compatible Programmers:**
- ST-Link V2
- ST-Link V3
- J-Link (Segger)
- Black Magic Probe

---

### 6.3 Flashing Firmware

```bash
# Using st-flash utility
st-flash write slcam.bin 0x08000000

# Using OpenOCD
openocd -f interface/stlink.cfg -f target/stm32f1x.cfg \
        -c "program slcam.elf verify reset exit"
```

---

## 7. Interface Summary Table

| Interface | Pins | Speed | Devices Connected | Driver Status | Priority |
|-----------|------|-------|-------------------|---------------|----------|
| UART1 | PA9, PA10 | 115200 bps | Ground Station (Debug) | Complete | High |
| CAN1 | PA11, PA12 | 500 kbps | Spacecraft Bus | Partial | High |
| I2C1 | PB6, PB7 | 100/400 kHz | OV2640 (Config) | Stub | High |
| SPI1 | PA5-PA7 | 18 MHz | OV2640 (Data) | Partial | High |
| SPI2 | PB13-PB15 | 18 MHz | W25Q128 Flash | Partial | High |
| SWD | PA13, PA14 | Variable | Programming/Debug | N/A | N/A |

---

## 8. Integration Guidelines

### 8.1 Adding a New UART Device

1. **Check pin availability** (UART2-5 are not yet configured)
2. **Configure GPIO pins** following UART1 pattern
3. **Initialize UART** using `uart_init()`
4. **Enable NVIC interrupt** for RX if needed
5. **Implement ISR** handler
6. **Update task** to use new UART port

---

### 8.2 Adding a New I2C Sensor

1. **Identify sensor I2C address** (7-bit)
2. **Ensure pin assignment** (PB6/PB7 for I2C1)
3. **Complete I2C driver** implementation (currently stub)
4. **Use `i2c_write_read()`** for register access
5. **Add sensor-specific driver** in `/firmware/drivers/sensor_name/`

---

### 8.3 Adding a New SPI Device

1. **Choose available SPI port** (SPI1 for camera, SPI2 for flash, both occupied)
2. **If needed, multiplex SPI** with different CS pins
3. **Configure CS pin** as GPIO output
4. **Implement device driver** with CS control
5. **Use `spi_xfer()`** for byte-level transfers
6. **Optionally use DMA** for bulk transfers

---

## 9. Troubleshooting

### 9.1 UART Issues

**Problem:** No output on UART
- Check baud rate matches terminal
- Verify TX pin is configured correctly (PA9)
- Ensure clock is enabled (RCC_USART1)
- Test with simple `uart_write()` call

**Problem:** Garbled characters
- Baud rate mismatch
- Clock frequency incorrect (verify 72 MHz)
- Noise on TX line (add ground wire)

---

### 9.2 CAN Issues

**Problem:** CAN bus off
- Check termination resistor (120Ω required)
- Verify bit timing configuration
- Check for short circuit on CANH/CANL
- Review transceiver power supply (3.3V)

**Problem:** No messages received
- Check filter configuration (may be too restrictive)
- Verify IRQ is enabled
- Check CAN bus activity with analyzer
- Ensure other nodes are transmitting

---

### 9.3 I2C Issues

**Problem:** No ACK from slave
- Wrong slave address (check 7-bit vs 8-bit)
- Pull-up resistors missing (4.7kΩ recommended)
- Slave device not powered
- Bus speed too fast (try 100 kHz)

**Problem:** Bus stuck low
- One device holding SDA/SCL low
- Send repeated STARTs to reset
- Power cycle all devices

---

### 9.4 SPI Issues

**Problem:** No data received
- Check MISO connection
- Verify clock polarity/phase (CPOL/CPHA)
- Ensure CS is toggling
- Measure SCK with oscilloscope

**Problem:** Data corruption
- Clock speed too fast
- Poor signal integrity (add ground plane)
- SPI mode mismatch

---

**Document Version:** 1.0
**Last Updated:** 2025-11-18
**Author:** SLCam Development Team
