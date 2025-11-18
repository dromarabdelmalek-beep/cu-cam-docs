# SLCam Data Path Architecture

## Overview

This document describes the data flow through the SLCam system, including image acquisition, storage, retrieval, and communication paths. Understanding the datapath is essential for optimizing performance, debugging data integrity issues, and implementing new features.

**Version:** 0.2.9
**Target Platform:** STM32F103C8T6 with OV2640 Camera and W25Q128 Flash

---

## 1. High-Level Data Flow

```
┌──────────────────────────────────────────────────────────────────┐
│                     SLCam Data Flow Overview                     │
└──────────────────────────────────────────────────────────────────┘

External World              SLCam System               External Storage
                                 │
┌─────────────┐           ┌──────▼───────┐           ┌─────────────┐
│  Spacecraft │ CAN Bus   │     STM32    │  SPI1     │   OV2640    │
│  Computer   │◄─────────►│  F103C8T6    │◄─────────►│   Camera    │
│             │  500kbps  │              │  18MHz    │   Sensor    │
└─────────────┘           │   MCU Core   │           └─────────────┘
                          │   ARM M3     │
┌─────────────┐           │              │           ┌─────────────┐
│   Ground    │ UART1     │  20 KB RAM   │  SPI2     │   W25Q128   │
│   Station   │◄─────────►│  64 KB Flash │◄─────────►│  16MB Flash │
│             │  115200   │              │  18MHz    │   Storage   │
└─────────────┘           └──────────────┘           └─────────────┘

Data Paths:
━━━━━━━━► Primary image data flow
- - - - ► Command/control flow
········► Telemetry/status flow
```

---

## 2. Image Acquisition Data Path

### 2.1 Image Capture Flow

```
┌─────────────────────────────────────────────────────────────────┐
│                    Image Capture Sequence                       │
└─────────────────────────────────────────────────────────────────┘

Step 1: Command Reception
   Spacecraft Computer
        │
        │ CAN Message: {cmd: CAPTURE_IMG, res: 1600x1200, fmt: RGB565}
        ▼
   CAN RX FIFO0 Interrupt (GPIO11)
        │
        │ can_receive()
        ▼
   Command Queue (FreeRTOS)
        │
        │ xQueueReceive()
        ▼
   Command Handler Task
        │
        │ Parse & Validate
        └─> xTaskNotifyGive(image_task)

Step 2: Sensor Configuration
   Image Capture Task
        │
        │ i2c_write(I2C_PORT, OV2640_ADDR, reg_config)
        ▼
   OV2640 Camera Sensor
        │
        │ Set Resolution: 1600x1200
        │ Set Format: RGB565
        │ Set Exposure: Auto
        │ Set Gain: Auto
        └─> Ready to Capture

Step 3: Image Acquisition
   Image Capture Task
        │
        │ ov2640_trigger_capture()
        ▼
   OV2640 Sensor Processing
        │
        │ Exposure Time (~1-100ms)
        │ Bayer Conversion
        │ RGB565 Encoding
        └─> Image Ready Flag

Step 4: Data Transfer (SPI1)
   DMA or Polling Transfer
        │
        │ SPI1 Read @ 18 MHz
        │ Transfer Rate: ~2.25 MB/s theoretical
        │ Transfer Time: ~850ms for 2MP RGB565 image
        ▼
   RAM Buffer (MCU)
        │
        │ Temporary storage
        │ Buffer size: Limited by 20KB RAM
        │ Strategy: Streaming or chunked transfer
        └─> Buffer Full Event

Step 5: Flash Storage (SPI2)
   Image Buffer in RAM
        │
        │ Page Write (256 bytes)
        │ W25qxx_WritePage(data, addr, 256)
        ▼
   W25Q128 Flash Memory
        │
        │ Write Speed: ~1 MB/s
        │ Total Write Time: ~1.9s for 2MP image
        │ Address: Sequential from base
        └─> Storage Complete

Step 6: Confirmation
   Image Metadata Generation
        │
        │ Timestamp, Address, Size, Checksum
        ▼
   CAN TX (GPIO12)
        │
        │ can_send({status: SUCCESS, metadata})
        ▼
   Spacecraft Computer
```

---

### 2.2 Image Data Formats and Sizes

| Format | Resolution | Bits/Pixel | Size (bytes) | Storage Capacity |
|--------|------------|------------|--------------|------------------|
| RGB565 | 1600×1200 | 16 | 3,840,000 | ~4 images |
| RGB565 | 800×600 | 16 | 960,000 | ~16 images |
| RGB565 | 640×480 | 16 | 614,400 | ~26 images |
| RGB565 | 320×240 | 16 | 153,600 | ~104 images |
| JPEG (High Quality) | 1600×1200 | ~8 (compressed) | ~300,000 | ~53 images |
| JPEG (Medium Quality) | 1600×1200 | ~4 (compressed) | ~150,000 | ~106 images |
| Grayscale | 1600×1200 | 8 | 1,920,000 | ~8 images |

**Note:** Flash capacity is 16,777,216 bytes (16 MB).

---

### 2.3 RAM Buffer Management

**Challenge:** STM32F103 has only 17 KB available RAM, but a single 1600×1200 RGB565 image requires 3.84 MB.

**Solution:** Streaming/Chunked Transfer

```
┌─────────────────────────────────────────────────────────────────┐
│              Streaming Buffer Architecture                      │
└─────────────────────────────────────────────────────────────────┘

OV2640 Camera                  STM32 MCU                W25Q128 Flash
    │                              │                         │
    │  ┌──────────────────────┐    │                         │
    │  │ Image Frame          │    │                         │
    │  │ 1600×1200 pixels     │    │                         │
    │  │ 3.84 MB total        │    │                         │
    │  └──────────────────────┘    │                         │
    │                              │                         │
    │ Chunk 1 (4 KB) ─────────────►│                         │
    │                              │ Buffer 1 (4 KB RAM)     │
    │                              │   │                     │
    │                              │   └─────────────────────►│ Write
    │ Chunk 2 (4 KB) ─────────────►│                         │
    │                              │ Buffer 2 (4 KB RAM)     │
    │                              │   │                     │
    │                              │   └─────────────────────►│ Write
    │ Chunk 3 (4 KB) ─────────────►│                         │
    │                              │ Buffer 1 (reused)       │
    │     ...                      │   ...                   │
    │                              │                         │
    │ Chunk N (last chunk) ────────►│                         │
    │                              │   └─────────────────────►│ Write
    │                              │                         │
    ▼                              ▼                         ▼
Transfer Complete             All Data Stored          Image Stored

Double Buffering Strategy:
- Buffer 1: Receive from SPI1 while Buffer 2 writes to SPI2
- Buffer 2: Receive from SPI1 while Buffer 1 writes to SPI2
- Minimizes latency and prevents data loss
```

**Buffer Allocation:**

```c
#define IMAGE_CHUNK_SIZE  4096  // 4 KB chunks

// Double buffer for streaming
uint8_t image_buffer_a[IMAGE_CHUNK_SIZE];
uint8_t image_buffer_b[IMAGE_CHUNK_SIZE];

typedef enum {
    BUFFER_A,
    BUFFER_B
} active_buffer_t;

// Streaming state machine
typedef enum {
    STREAM_IDLE,
    STREAM_RECEIVING,
    STREAM_WRITING,
    STREAM_COMPLETE
} stream_state_t;
```

**Memory Usage:**
- **Image Buffers:** 8 KB (2 × 4 KB)
- **Task Stacks:** ~1 KB
- **FreeRTOS Overhead:** ~1 KB
- **Available:** ~7 KB for other uses

---

## 3. Flash Memory Data Path

### 3.1 Flash Memory Organization

```
┌─────────────────────────────────────────────────────────────────┐
│              W25Q128 Flash Memory Layout (16 MB)                │
└─────────────────────────────────────────────────────────────────┘

Address Range          Purpose                        Size
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
0x000000 - 0x0FFFFF    Image Storage (Primary)        1 MB
0x100000 - 0xEFFFFF    Image Storage (Extended)       14 MB
0xF00000 - 0xF0FFFF    Metadata/Index                 64 KB
0xF10000 - 0xFEFFFF    Reserved                       960 KB
0xFF0000 - 0xFFFFFF    Configuration/Calibration      64 KB
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Image Storage Details:
┌────────────┬────────────┬────────────┬────────────┬─────┐
│  Image 1   │  Image 2   │  Image 3   │  Image 4   │ ... │
│  150 KB    │  150 KB    │  150 KB    │  150 KB    │     │
│  (JPEG)    │  (JPEG)    │  (JPEG)    │  (JPEG)    │     │
└────────────┴────────────┴────────────┴────────────┴─────┘
Address: 0x000000    0x025800    0x04B000    0x070800

Metadata Index Structure (64 KB):
┌─────────────────────────────────────────────────────────────┐
│  Entry 1  │  Entry 2  │  Entry 3  │  ...  │  Entry 512      │
│  128 B    │  128 B    │  128 B    │       │  128 B          │
└─────────────────────────────────────────────────────────────┘

Each Metadata Entry (128 bytes):
- Image ID: 4 bytes
- Timestamp: 8 bytes (Unix epoch or mission time)
- Flash Address: 4 bytes
- Image Size: 4 bytes
- Resolution: 4 bytes (width, height)
- Format: 2 bytes (RGB565, JPEG, etc.)
- Checksum/CRC: 4 bytes
- Exposure Settings: 8 bytes
- GPS Coordinates: 16 bytes (lat, lon, alt, time)
- Reserved: 74 bytes
```

---

### 3.2 Flash Write Operations

**Write Granularity:**
- **Page Size:** 256 bytes (smallest write unit)
- **Sector Size:** 4 KB (smallest erase unit)
- **Block Size:** 64 KB (faster erase option)

**Write Sequence:**

```
┌─────────────────────────────────────────────────────────────────┐
│                   Flash Write Sequence                          │
└─────────────────────────────────────────────────────────────────┘

1. Write Enable Command
   │
   │ W25qxx_WriteEnable()
   │ Command: 0x06
   ▼
   Flash Status: Write Enabled

2. Erase Sector (if needed)
   │
   │ W25qxx_EraseSector(sector_addr)
   │ Command: 0x20 + 24-bit address
   │ Duration: 45-400 ms typical
   ▼
   Sector Erased (all bytes = 0xFF)

3. Page Program
   │
   │ W25qxx_WritePage(data, addr, size)
   │ Command: 0x02 + 24-bit address + data
   │ Size: 1-256 bytes
   │ Duration: 0.4-3 ms per page
   ▼
   Page Written

4. Wait for Completion
   │
   │ Poll Status Register (SR1)
   │ Check BUSY bit (bit 0)
   ▼
   Write Complete (BUSY = 0)

5. Verify (Optional)
   │
   │ W25qxx_ReadBytes(verify_buffer, addr, size)
   │ Compare with original data
   ▼
   Data Integrity Confirmed
```

**Performance:**
- **Page Write Time:** 0.4-3 ms (typical 0.7 ms)
- **Sector Erase Time:** 45-400 ms (typical 150 ms)
- **Block Erase Time:** 150-1000 ms (typical 400 ms)
- **Sequential Write Speed:** ~1 MB/s (limited by erase overhead)

---

### 3.3 Flash Read Operations

**Read Sequence:**

```
1. Read Data Command
   │
   │ W25qxx_ReadBytes(buffer, addr, size)
   │ Command: 0x03 + 24-bit address
   │ Clock Speed: Up to 50 MHz (standard read)
   ▼
   Data transferred via SPI2

2. Fast Read (Optional)
   │
   │ Command: 0x0B + 24-bit address + dummy byte
   │ Clock Speed: Up to 104 MHz
   ▼
   Faster data transfer

3. Data Reception
   │
   │ SPI2 MISO pin receives data
   │ DMA or polling transfer to RAM buffer
   ▼
   Data available in RAM buffer
```

**Performance:**
- **Standard Read:** ~6 MB/s @ 50 MHz SPI
- **Fast Read:** ~12 MB/s @ 104 MHz SPI (limited by MCU SPI max speed)
- **Actual (18 MHz SPI):** ~2.25 MB/s

---

## 4. Communication Data Paths

### 4.1 CAN Bus Data Path

```
┌─────────────────────────────────────────────────────────────────┐
│                     CAN Bus Communication                       │
└─────────────────────────────────────────────────────────────────┘

Transmit Path (MCU → Spacecraft):
   Application Layer
        │
        │ can_message_t msg = {id, data, dlc}
        ▼
   CAN Driver (can.c)
        │
        │ can_send(CAN1, &msg)
        ▼
   CAN Peripheral (CAN1)
        │
        │ Load TX mailbox
        │ Start transmission
        ▼
   CAN_TX Pin (GPIO12)
        │
        │ CANH/CANL differential signal
        ▼
   TCAN330 Transceiver
        │
        │ Convert to differential voltage
        ▼
   CAN Bus (Spacecraft Network)


Receive Path (Spacecraft → MCU):
   CAN Bus (Spacecraft Network)
        │
        │ CANH/CANL differential signal
        ▼
   TCAN330 Transceiver
        │
        │ Convert to logic level
        ▼
   CAN_RX Pin (GPIO11)
        │
        │ Signal to CAN peripheral
        ▼
   CAN Peripheral (CAN1)
        │
        │ RX FIFO0 interrupt
        ▼
   USB_LP_CAN_RX0_IRQHandler
        │
        │ can_receive(CAN1, &msg)
        ▼
   Command Queue (FreeRTOS)
        │
        │ xQueueSendFromISR()
        ▼
   Command Handler Task
        │
        │ xQueueReceive()
        │ Parse message
        └─> Execute command
```

**CAN Message Format:**

```
Standard CAN Frame (11-bit ID):
┌─────┬────┬─────┬─────┬─────────────────────────┬─────┬─────┐
│ SOF │ ID │ RTR │ IDE │ DLC │   Data (0-8 bytes)  │ CRC │ EOF │
│ 1b  │11b │ 1b  │ 1b  │ 4b  │   0-64 bits         │ 15b │ 7b  │
└─────┴────┴─────┴─────┴─────────────────────────┴─────┴─────┘

SLCam CAN ID Allocation:
- 0x100-0x10F: Commands to SLCam
- 0x110-0x11F: Responses from SLCam
- 0x120-0x12F: Telemetry data
- 0x130-0x13F: Image metadata
- 0x140-0x14F: Image data packets
```

**CAN Timing @ 500 kbps:**

| Parameter | Value | Notes |
|-----------|-------|-------|
| Bit Time | 2 μs | 1 / 500 kbps |
| Max Frame Size | 130 bits | Standard frame with 8 data bytes |
| Frame Time | 260 μs | 130 bits × 2 μs |
| Max Throughput | ~3850 frames/s | Theoretical |
| Effective Data Rate | ~30 KB/s | With protocol overhead |

**Image Transfer Over CAN:**

For a 150 KB JPEG image:
- **Data per frame:** 8 bytes
- **Frames needed:** 18,750 frames
- **Transfer time:** ~5 seconds (at max throughput)
- **Realistic time:** ~8-10 seconds (with acknowledgments and overhead)

---

### 4.2 UART Data Path

```
┌─────────────────────────────────────────────────────────────────┐
│                   UART Communication (Debug)                    │
└─────────────────────────────────────────────────────────────────┘

Transmit Path (MCU → Ground Station):
   sys_log_print_msg("Hello")
        │
        │ Format string
        ▼
   UART Driver (uart.c)
        │
        │ uart_write(UART1, data, size)
        ▼
   USART1 Peripheral
        │
        │ Load data register (USART_DR)
        │ Wait for TXE flag
        ▼
   UART1_TX Pin (GPIO9)
        │
        │ 3.3V logic level serial data
        │ 115200 baud, 8N1
        ▼
   Ground Station Serial Console


Receive Path (Ground Station → MCU):
   Ground Station Serial Console
        │
        │ Send characters
        ▼
   UART1_RX Pin (GPIO10)
        │
        │ 3.3V logic level serial data
        ▼
   USART1 Peripheral
        │
        │ Shift register fills
        │ RXNE interrupt triggered
        ▼
   USART1_IRQHandler
        │
        │ Read USART_DR
        │ Store in circular buffer
        ▼
   RX Circular Buffer (256 bytes)
        │
        │ Application reads via uart_read()
        ▼
   Command Parser / Application
```

**UART Performance @ 115200 baud:**

| Parameter | Value | Notes |
|-----------|-------|-------|
| Bit Rate | 115200 bps | ~14.4 KB/s theoretical |
| Bit Time | 8.68 μs | 1 / 115200 |
| Byte Time | 86.8 μs | 10 bits (start + 8 data + stop) |
| Effective Data Rate | ~11.5 KB/s | With overhead |

---

### 4.3 I2C Data Path (Sensor Configuration)

```
┌─────────────────────────────────────────────────────────────────┐
│              I2C Communication (Sensor Config)                  │
└─────────────────────────────────────────────────────────────────┘

Write to OV2640 Register:
   Application
        │
        │ ov2640_set_resolution(RES_1600x1200)
        ▼
   OV2640 Driver
        │
        │ Prepare register writes
        │ uint8_t data[] = {reg_addr, value}
        ▼
   I2C Driver (i2c.c)
        │
        │ i2c_write(I2C_PORT, 0x30, data, size)
        ▼
   I2C Peripheral
        │
        │ Generate START condition
        │ Send slave address (0x30) + Write bit
        │ Wait for ACK
        │ Send register address
        │ Wait for ACK
        │ Send data byte
        │ Wait for ACK
        │ Generate STOP condition
        ▼
   OV2640 Camera Sensor
        │
        │ Register updated
        └─> Configuration applied


Read from OV2640 Register:
   Application
        │
        │ ov2640_read_id(&chip_id)
        ▼
   OV2640 Driver
        │
        │ Prepare register address
        ▼
   I2C Driver (i2c.c)
        │
        │ i2c_write_read(I2C_PORT, 0x30, reg_addr, 1, buffer, 1)
        ▼
   I2C Peripheral
        │
        │ Generate START
        │ Send slave address (0x30) + Write
        │ Send register address
        │ Generate REPEATED START
        │ Send slave address (0x30) + Read
        │ Read data byte
        │ Send NACK (last byte)
        │ Generate STOP
        ▼
   Application receives data
```

**I2C Timing @ 400 kHz (Fast Mode):**

| Parameter | Value | Notes |
|-----------|-------|-------|
| Clock Speed | 400 kHz | 2.5 μs per bit |
| Byte Transfer Time | ~23 μs | 9 bits (8 data + ACK) |
| Single Register Write | ~50 μs | Including START/STOP overhead |
| Bulk Configuration | ~5 ms | 100 register writes |

---

## 5. Data Synchronization and Timing

### 5.1 SPI Bus Arbitration

**Challenge:** OV2640 (SPI1) and W25Q128 (SPI2) are on separate SPI buses, but MCU has limited bandwidth.

**Solution:**

```
Time ───────────────────────────────────────────────────────────►

Camera Capture Phase (850 ms):
[═══════════════════════════════════════════]
│                                            │
└─► SPI1 Active (reading from camera)        └─► SPI1 Idle

Flash Write Phase (1.9 s):
                                             [═══════════════════════════════════════════════]
                                             │
                                             └─► SPI2 Active (writing to flash)

Total Image Acquisition Time: ~2.75 seconds

Optimized with Double Buffering:
[═══SPI1═══][═══SPI1═══][═══SPI1═══]
    └─[SPI2]─┘   └─[SPI2]─┘   └─[SPI2]─┘

Overlapped Time: ~1.5 seconds (45% faster)
```

---

### 5.2 FreeRTOS Task Synchronization

```
┌─────────────────────────────────────────────────────────────────┐
│              Task Synchronization for Image Capture             │
└─────────────────────────────────────────────────────────────────┘

Command Handler Task (Priority 4)
    │
    │ Receives CAN command
    │ Validates parameters
    └─> xTaskNotifyGive(image_capture_task)

Image Capture Task (Priority 3)
    │
    │ ulTaskNotifyTake(true, timeout)
    │
    ├─> xSemaphoreTake(spi1_mutex)
    │   ├─> ov2640_capture()
    │   └─> xSemaphoreGive(spi1_mutex)
    │
    ├─> xSemaphoreTake(spi2_mutex)
    │   ├─> W25qxx_WritePage(...)
    │   └─> xSemaphoreGive(spi2_mutex)
    │
    └─> xQueueSend(telemetry_queue, &metadata)

Telemetry Task (Priority 2)
    │
    │ xQueueReceive(telemetry_queue, &data)
    │
    └─> can_send(CAN1, &telemetry_msg)

Synchronization Primitives:
- Task Notifications: Lightweight event signaling
- Mutexes: Protect shared SPI buses
- Queues: Pass data between tasks (metadata, commands)
- Event Groups: Signal system state (initialization complete, etc.)
```

---

## 6. Data Integrity and Error Handling

### 6.1 Checksum and CRC

**Flash Storage Integrity:**

```c
typedef struct {
    uint32_t image_id;
    uint32_t flash_addr;
    uint32_t size;
    uint32_t crc32;        // CRC-32 checksum
} image_metadata_t;

// Calculate CRC before storage
uint32_t crc = calculate_crc32(image_buffer, size);

// Verify on readback
uint32_t verify_crc = calculate_crc32(read_buffer, size);
if (crc != verify_crc) {
    // Data corruption detected
    sys_log_print_msg("ERROR: Image CRC mismatch");
    return ERROR_DATA_CORRUPT;
}
```

**CAN Message Integrity:**

CAN protocol provides built-in 15-bit CRC for each frame.

**UART Data Integrity:**

UART1 is configured without parity (8N1) for debug output. For critical data transfer, implement application-level checksums.

---

### 6.2 Error Recovery

**Flash Write Failure:**

```c
int8_t write_image_to_flash(uint8_t *data, uint32_t size)
{
    uint32_t addr = get_next_image_address();
    uint8_t retries = 3;

    while (retries--) {
        // Erase sectors
        erase_flash_sectors(addr, size);

        // Write data
        write_flash_pages(data, addr, size);

        // Verify
        if (verify_flash_data(data, addr, size) == SUCCESS) {
            return SUCCESS;
        }

        sys_log_print_log("Flash write failed, retries left: %d", retries);
        vTaskDelay(pdMS_TO_TICKS(10));  // Brief delay before retry
    }

    return ERROR_FLASH_WRITE;
}
```

**CAN Bus Timeout:**

```c
int8_t send_can_message_reliable(can_message_t *msg)
{
    uint8_t retries = 5;
    uint32_t timeout_ms = 100;

    while (retries--) {
        if (can_send(CAN1, msg) == SUCCESS) {
            // Wait for acknowledgment
            if (wait_for_ack(msg->id, timeout_ms) == SUCCESS) {
                return SUCCESS;
            }
        }

        vTaskDelay(pdMS_TO_TICKS(50));
    }

    return ERROR_CAN_TIMEOUT;
}
```

---

## 7. Performance Optimization

### 7.1 DMA (Direct Memory Access) Integration

**Challenge:** Polling SPI transfers consume CPU cycles.

**Solution:** Use DMA for bulk transfers.

```c
// DMA Configuration for SPI2 RX (Flash Read)
dma_channel_reset(DMA1, DMA_CHANNEL4);  // SPI2_RX
dma_set_peripheral_address(DMA1, DMA_CHANNEL4, (uint32_t)&SPI2_DR);
dma_set_memory_address(DMA1, DMA_CHANNEL4, (uint32_t)buffer);
dma_set_number_of_data(DMA1, DMA_CHANNEL4, size);
dma_set_read_from_peripheral(DMA1, DMA_CHANNEL4);
dma_set_memory_increment_mode(DMA1, DMA_CHANNEL4);
dma_enable_channel(DMA1, DMA_CHANNEL4);

// Start transfer
spi_enable_tx_dma(SPI2);
spi_enable_rx_dma(SPI2);

// Wait for completion (task blocks)
ulTaskNotifyTake(pdTRUE, pdMS_TO_TICKS(1000));  // Woken by DMA ISR

// DMA ISR
void dma1_channel4_isr(void) {
    if (dma_get_interrupt_flag(DMA1, DMA_CHANNEL4, DMA_TCIF)) {
        dma_clear_interrupt_flags(DMA1, DMA_CHANNEL4, DMA_TCIF);
        // Notify waiting task
        BaseType_t xHigherPriorityTaskWoken = pdFALSE;
        vTaskNotifyGiveFromISR(image_task_handle, &xHigherPriorityTaskWoken);
        portYIELD_FROM_ISR(xHigherPriorityTaskWoken);
    }
}
```

**Performance Gain:**
- **Polling:** CPU 100% busy during transfer
- **DMA:** CPU free for other tasks (0% busy for transfer itself)
- **Latency:** No change (same transfer speed)
- **Throughput:** Same, but CPU available for parallel operations

---

### 7.2 Flash Page Alignment

**Issue:** Writing non-aligned data requires read-modify-write.

**Optimization:**

```c
// BAD: Unaligned write (slow)
W25qxx_WritePage(data, 0x000123, 256);  // Address not page-aligned

// GOOD: Page-aligned write (fast)
W25qxx_WritePage(data, 0x000100, 256);  // Address = N × 256

// Helper function
static inline uint32_t align_to_page(uint32_t addr) {
    return (addr / 256) * 256;
}
```

---

## 8. Bandwidth Analysis

### 8.1 Theoretical vs. Actual Throughput

| Interface | Theoretical | Actual (Measured) | Limiting Factor |
|-----------|-------------|-------------------|-----------------|
| SPI1 (Camera) | 18 Mbps (2.25 MB/s) | ~1.5 MB/s | Camera output speed |
| SPI2 (Flash) | 18 Mbps (2.25 MB/s) | ~1.0 MB/s | Write page overhead |
| CAN | 500 kbps (62.5 KB/s) | ~30 KB/s | Protocol overhead |
| UART1 | 115.2 kbps (14.4 KB/s) | ~11.5 KB/s | Start/stop bits |
| I2C | 400 kHz (~50 KB/s) | ~40 KB/s | ACK/NACK overhead |

---

### 8.2 Bottleneck Identification

**Scenario:** Capture and store 1600×1200 RGB565 image (3.84 MB)

| Stage | Time (Optimized) | Bottleneck |
|-------|------------------|------------|
| Camera Capture | 850 ms | Camera sensor processing |
| SPI1 Transfer | 850 ms | Overlapped with capture |
| RAM Buffering | < 10 ms | Double buffer overhead |
| SPI2 Transfer (Flash) | 1.9 s | Flash page write speed |
| **Total** | **~2.75 s** | **Flash write speed** |

**Improvement Strategy:**
1. Use JPEG compression (reduce size by 50-80%)
2. Lower resolution for non-critical images
3. Optimize flash erase strategy (erase ahead of time)

---

## 9. Data Flow Diagrams by Use Case

### 9.1 Use Case: Single Image Capture

```
[CAN Command] → [Image Capture Task] → [OV2640 Config via I2C]
                        ↓
                [OV2640 Capture Image]
                        ↓
                [SPI1 Transfer to RAM Buffer]
                        ↓
                [Flash Write via SPI2]
                        ↓
                [Store Metadata]
                        ↓
                [CAN Acknowledgment] → [Spacecraft Computer]
```

---

### 9.2 Use Case: Image Download

```
[CAN Request: img_id] → [Command Handler]
                        ↓
                [Lookup Metadata: addr, size]
                        ↓
                [Read from Flash via SPI2]
                        ↓
                [Chunk Data into CAN frames]
                        ↓
                [Send Frame 1] → [Wait ACK] → [Send Frame 2] → ...
                        ↓
                [All Frames Sent]
                        ↓
                [CAN Transfer Complete] → [Spacecraft Computer]
```

---

### 9.3 Use Case: Telemetry Reporting

```
[Telemetry Task (Periodic Timer)]
        ↓
[Collect System Status]:
    - Temperature (ADC)
    - Free Flash Space
    - Image Count
    - Task States
    - Error Counters
        ↓
[Format Telemetry Packet]
        ↓
[CAN Broadcast: ID 0x120] → [Spacecraft Computer]
        ↓
[Also Send via UART1] → [Ground Station Debug Console]
```

---

## 10. Summary

### Key Datapath Characteristics

| Aspect | Description |
|--------|-------------|
| **Primary Datapath** | Camera (SPI1) → RAM Buffer → Flash (SPI2) |
| **Control Path** | CAN Bus (commands and telemetry) |
| **Debug Path** | UART1 (logging and diagnostics) |
| **Configuration Path** | I2C (sensor setup) |
| **Storage Capacity** | 16 MB (53-106 JPEG images) |
| **Capture Time** | ~2.75 seconds per 2MP image |
| **Download Speed** | ~30 KB/s via CAN |
| **Main Bottleneck** | Flash write speed (~1 MB/s) |

### Optimization Recommendations

1. **Enable DMA** for SPI transfers to free CPU
2. **Use JPEG compression** to reduce storage and transfer time
3. **Implement double buffering** for overlapped I/O
4. **Optimize CAN protocol** with larger payload aggregation
5. **Pre-erase flash sectors** during idle time
6. **Add CRC verification** for data integrity
7. **Use task notifications** instead of queues for low-latency signaling

---

**Document Version:** 1.0
**Last Updated:** 2025-11-18
**Author:** SLCam Development Team
