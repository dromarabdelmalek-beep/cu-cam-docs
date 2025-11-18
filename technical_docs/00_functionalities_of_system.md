# SLCam System Functionalities

## Overview

**SLCam (SpaceLab Camera)** is a camera payload designed for nanosatellite missions to capture Earth imagery from space. This document describes the core functionalities and capabilities of the SLCam system.

**Version:** 0.2.9
**Organization:** SpaceLab-UFSC (Federal University of Santa Catarina)
**Status:** In Development

---

## 1. Primary Functionalities

### 1.1 Image Acquisition and Storage

**Purpose:** Capture high-resolution images of Earth from orbit and store them for later retrieval.

**Specifications:**
- **Image Resolution:** Up to 1600 x 1200 pixels (2 megapixels)
- **Sensor Type:** RGB CMOS (OV2640)
- **Pixel Size:** 2.2 x 2.2 μm
- **Field of View:** 68° (with 6mm M12 lens)
- **Storage Capacity:** 16 MB non-volatile flash memory (W25Q128)
- **Image Storage Capacity:** Approximately 110 images at 2MP resolution
- **Interface:** SPI for high-speed data transfer

**Operation Flow:**
1. Receive image capture command via CAN bus
2. Configure OV2640 sensor via I2C
3. Trigger image capture
4. Stream image data via SPI1 to MCU
5. Buffer image data in RAM
6. Transfer data to W25Q128 flash memory via SPI2
7. Send confirmation/metadata via CAN bus

**Current Status:** Hardware ready, driver implementation in progress

---

### 1.2 Real-Time Task Scheduling

**Purpose:** Manage concurrent operations using a real-time operating system to ensure deterministic behavior and timing guarantees.

**Features:**
- **RTOS:** FreeRTOS Kernel v10.5.1
- **Scheduler Type:** Preemptive multitasking
- **Priority Levels:** 5 configurable levels
- **Tick Rate:** 1000 Hz (1 ms resolution)
- **Task Management:** Create, suspend, resume, delete tasks
- **Synchronization:** Event groups, semaphores, queues
- **Memory Management:** Static allocation preferred for space constraints

**Benefits:**
- Deterministic task execution
- Priority-based scheduling for critical operations
- Resource sharing without conflicts
- Efficient CPU utilization

**Current Status:** Fully implemented and operational

---

### 1.3 Serial Communication

**Purpose:** Enable communication with ground stations, spacecraft bus, and external peripherals.

#### 1.3.1 UART (Universal Asynchronous Receiver/Transmitter)

**Applications:**
- Debug logging and diagnostics
- Ground station telemetry during pre-flight testing
- Firmware development and debugging

**Specifications:**
- **Available Ports:** 5 (UART1-5)
- **UART1 Status:** Fully implemented
- **UART2-5 Status:** Stub implementation (TODO)
- **Default Baud Rate:** 115200 bps (configurable)
- **Data Bits:** 8 or 9
- **Parity:** None, odd, or even
- **Stop Bits:** 0.5, 1, 1.5, or 2
- **Flow Control:** None, RTS, CTS, or RTS/CTS

**UART1 Pin Assignment:**
- TX: GPIO9 (GPIOA)
- RX: GPIO10 (GPIOA)

#### 1.3.2 CAN (Controller Area Network)

**Applications:**
- Primary spacecraft onboard data bus
- Command and data handling with satellite main computer
- Telemetry and command exchange
- Inter-payload communication

**Specifications:**
- **Standard:** CAN 2.0B
- **Bitrate:** 500 kbps
- **Identifier:** 11-bit standard
- **Transceiver:** TCAN330G (Texas Instruments)
- **Max Speed:** Up to 5 Mbps (hardware capable)
- **Protocol Support:** CubeSat Space Protocol (CSP) library included

**CAN Pin Assignment:**
- CAN_RX: GPIO11 (GPIOA)
- CAN_TX: GPIO12 (GPIOA)

**Message Types:**
- Image capture commands
- Configuration updates
- Status reports
- Telemetry data
- Image metadata

**Current Status:** Basic initialization complete, message handling in development

#### 1.3.3 I2C (Inter-Integrated Circuit)

**Applications:**
- OV2640 camera sensor configuration
- Future sensor/peripheral integration

**Specifications:**
- **Available Ports:** 3 (I2C_PORT_0, I2C_PORT_1, I2C_PORT_2)
- **Speed:** 100 kbps (standard) or 400 kbps (fast mode)
- **Addressing:** 7-bit slave addresses
- **Timeout:** 10,000 cycles

**Current Status:** Stub implementation

#### 1.3.4 SPI (Serial Peripheral Interface)

**Applications:**
- High-speed data transfer from OV2640 camera
- Flash memory read/write operations
- External device connectivity

**Specifications:**
- **Available Ports:** 2 (SPI1, SPI2)
- **SPI1:** Connected to OV2640 camera sensor
- **SPI2:** Connected to external 6-pin PicoBlade connector
- **Clock Speed:** Up to 18 MHz (configurable)

**Current Status:** Hardware ready, driver implementation in progress

---

### 1.4 Power Management

**Purpose:** Efficiently manage power consumption and ensure safe operation within spacecraft power budget.

**Components:**
- **Load Switch:** TPS2010AD for controlled power distribution
- **Operating Voltage:** 3.3V regulated
- **Power Consumption (Estimated):**
  - Idle: ~40 mA
  - Image Capture: ~140 mA
  - Peak: ~200 mA

**Features:**
- Controlled power sequencing
- Protection against overcurrent
- Low-power sleep modes (future implementation)

**Current Status:** Basic power distribution implemented

---

### 1.5 System Initialization and Diagnostics

**Purpose:** Ensure all subsystems are properly initialized and provide health monitoring.

#### System Initialization Sequence

1. **Clock Configuration:** 72 MHz system clock using 8 MHz external crystal with PLL
2. **GPIO Initialization:** Configure all required pins
3. **Peripheral Initialization:** Initialize UART, CAN, I2C, SPI
4. **RTOS Startup:** Create and start tasks
5. **Device Initialization:** Initialize camera sensor and flash memory
6. **Self-Test:** Verify all subsystems operational

#### Diagnostics and Health Monitoring

**Heartbeat Indicator:**
- **Type:** LED toggle on GPIO13 (GPIOC)
- **Frequency:** 2 Hz (500 ms period)
- **Purpose:** Visual confirmation of system operation

**Logging System:**
- **Interface:** UART1
- **Format:** Timestamped text messages
- **Levels:** DEBUG, INFO, WARNING, ERROR
- **Output:** Serial console at 115200 baud

**Status Reporting:**
- FreeRTOS version information
- Task creation success/failure
- Peripheral initialization status
- Error codes for diagnostics

**Current Status:** Fully implemented

---

### 1.6 Spacecraft Integration

**Purpose:** Seamless integration with CubeSat and nanosatellite platforms.

**Standards Compliance:**
- **CubeSat Standards:** Mechanical and electrical compliance
- **Communication Protocol:** CubeSat Space Protocol (CSP) ready
- **Power Budget:** Compatible with typical 3U CubeSat power systems

**Integration Features:**
- **CAN Bus Interface:** Standard spacecraft communication
- **Modular Design:** Easy integration into PC/104 stack or custom interface
- **Aluminum Enclosure:** Electromagnetic shielding and structural integrity
- **Mounting:** Standard mounting holes for CubeSat rails

**External Connectors:**
- **J1:** SPI/Power (PicoBlade 6-pin)
- **J2:** UART Debug (PicoBlade 3-pin)
- **J3:** CAN Interface (PicoBlade 3-pin)
- **J4:** JTAG Programming (4-pin angled header)
- **J5:** Image Sensor Module (8-pin straight header)

**Current Status:** Hardware interfaces ready, CSP protocol integration pending

---

## 2. Advanced Functionalities (Planned/Future)

### 2.1 Image Processing

**Planned Features:**
- On-board image compression (JPEG)
- Thumbnail generation
- Image quality assessment
- Region of interest (ROI) extraction
- Basic image enhancement (contrast, brightness)

**Constraints:**
- Limited RAM (20 KB total, 17 KB available)
- Processing must not interfere with real-time operations
- May require streaming processing algorithms

**Status:** Not yet implemented

---

### 2.2 Autonomous Image Management

**Planned Features:**
- Automatic image capture based on orbit position
- Storage management (oldest image deletion when full)
- Priority-based image retention
- Automated image downlink scheduling

**Status:** Not yet implemented

---

### 2.3 Thermal Management

**Planned Features:**
- Temperature monitoring (internal sensor)
- Thermal throttling during high-power operations
- Temperature telemetry reporting
- Safe mode activation on overheat

**Status:** Not yet implemented

---

### 2.4 Advanced Power Management

**Planned Features:**
- Dynamic power scaling based on available power
- Sleep mode during eclipse periods
- Wake-on-CAN for low-power operation
- Power budget compliance reporting

**Status:** Basic power management only

---

### 2.5 Redundancy and Fault Tolerance

**Planned Features:**
- Watchdog timer implementation
- Error detection and correction (EDAC) for RAM
- Flash memory wear leveling
- Bad block management for flash
- Automatic system recovery from faults

**Status:** Basic fault detection only

---

## 3. System Capabilities Summary

| Functionality | Status | Priority |
|---------------|--------|----------|
| Image Acquisition | In Progress | High |
| Flash Storage | Library Available | High |
| Real-Time Scheduling | Complete | High |
| UART Communication (Port 1) | Complete | High |
| CAN Communication | Partial | High |
| Heartbeat/Health Check | Complete | Medium |
| System Logging | Complete | Medium |
| I2C Communication | Stub | Medium |
| SPI Communication | Partial | High |
| Image Processing | Not Started | Low |
| Autonomous Operation | Not Started | Medium |
| Thermal Management | Not Started | Medium |
| Advanced Power Management | Not Started | Low |
| Fault Tolerance | Not Started | Medium |

---

## 4. Operational Modes

### 4.1 Initialization Mode

**Description:** System startup and self-test.

**Duration:** ~2 seconds

**Activities:**
- Clock initialization
- Peripheral configuration
- Memory tests
- Device discovery
- Status reporting

---

### 4.2 Standby Mode

**Description:** Low-activity state waiting for commands.

**Power Consumption:** ~40 mA

**Activities:**
- CAN bus monitoring
- Heartbeat LED active
- Ready to receive commands

---

### 4.3 Image Capture Mode

**Description:** Active image acquisition and storage.

**Power Consumption:** ~140 mA

**Activities:**
- Camera sensor activation
- Image data streaming
- Flash memory write operations
- Progress reporting

---

### 4.4 Data Transfer Mode (Future)

**Description:** Downlink captured images to ground station.

**Activities:**
- Flash memory read operations
- Data packetization
- CAN bus transmission
- Transfer verification

---

### 4.5 Configuration Mode

**Description:** Receive and apply configuration updates.

**Activities:**
- Parameter updates (exposure, resolution, etc.)
- Flash memory management commands
- System diagnostics requests

---

## 5. Performance Specifications

### Timing Characteristics

| Parameter | Value | Notes |
|-----------|-------|-------|
| System Clock | 72 MHz | STM32F103C8T6 maximum |
| Task Tick Rate | 1 kHz (1 ms) | FreeRTOS scheduler |
| Heartbeat Period | 500 ms | Visual health indicator |
| Startup Time | ~2 seconds | Initialization to ready |
| Image Capture Time | TBD | Depends on resolution |
| Flash Write Speed | ~1 MB/s | W25Q128 typical |

### Memory Resources

| Resource | Capacity | Allocated | Available |
|----------|----------|-----------|-----------|
| Flash (Program) | 64 KB | ~40 KB | ~24 KB |
| RAM | 20 KB | 3 KB (reserve) | 17 KB |
| External Flash | 16 MB | 0 (initial) | 16 MB |

### Communication Bandwidth

| Interface | Speed | Application |
|-----------|-------|-------------|
| UART1 | 115200 bps | Debug/telemetry |
| CAN | 500 kbps | Spacecraft bus |
| I2C | 100-400 kbps | Sensor config |
| SPI1/SPI2 | Up to 18 MHz | Camera, flash memory |

---

## 6. Use Cases

### Use Case 1: Manual Image Capture

1. Ground station sends image capture command via CAN
2. SLCam receives command and validates parameters
3. Camera sensor configured via I2C
4. Image captured and buffered in RAM
5. Image written to flash memory at next available address
6. Metadata (timestamp, address, size) sent via CAN
7. Confirmation message sent to ground station

---

### Use Case 2: Scheduled Image Capture (Future)

1. SLCam configured with orbit position triggers
2. GPS time or position received from spacecraft bus
3. Trigger condition met (e.g., over target region)
4. Automatic image capture initiated
5. Image stored with geolocation metadata
6. Notification sent via CAN

---

### Use Case 3: Image Download

1. Ground station requests image list via CAN
2. SLCam sends metadata for all stored images
3. Ground station selects image for download
4. SLCam reads image from flash memory
5. Image data sent in packets via CAN
6. Ground station acknowledges each packet
7. Transfer complete confirmation sent

---

### Use Case 4: System Diagnostics

1. Ground station requests health check via CAN
2. SLCam collects system status:
   - Temperature (future)
   - Power consumption
   - Memory usage
   - Task status
   - Error counters
3. Status report sent via CAN or UART
4. Ground operator analyzes health data

---

## 7. Integration with Firmware Modification

To add new sensors or services, developers should:

1. **Identify Required Interfaces:** Determine which communication protocol (UART, I2C, SPI, CAN) the new device uses
2. **Check Pin Availability:** Refer to pin mapping documentation
3. **Implement Device Driver:** Create driver in `/firmware/drivers/` following existing patterns
4. **Create FreeRTOS Task:** Add task in `/firmware/tasks/` for device management
5. **Update Initialization:** Add device init to startup task
6. **Configure Priorities:** Assign appropriate task priority
7. **Test Integration:** Verify device operation and timing constraints

See additional documentation files for detailed procedures.

---

## 8. Limitations and Constraints

### Hardware Limitations

- **RAM:** Only 17 KB available for application (insufficient for full image buffering)
- **Flash Storage:** 16 MB limits total mission images
- **Processing Power:** Limited image processing capabilities
- **Single SPI Bus:** Shared between camera and flash requires careful timing

### Software Limitations

- **No Dynamic Memory:** FreeRTOS heap limited to static allocation
- **Task Limit:** 5 priority levels limits concurrent operations
- **No File System:** Flash memory uses raw addressing (no FAT, etc.)
- **Minimal Error Recovery:** Limited fault tolerance implemented

### Environmental Considerations

- **Temperature Range:** Commercial-grade components (0°C to 70°C typically)
- **Radiation:** No radiation hardening (limited mission duration recommended)
- **Vibration:** Tested for launch loads (SpaceLab standards)

---

## 9. Compliance and Standards

### Software Standards

- **Coding Standard:** MISRA-C guidelines (partially)
- **RTOS:** FreeRTOS v10.5.1 (MIT License)
- **HAL:** libopencm3 (LGPL-3.0)

### Hardware Standards

- **CubeSat Compliance:** Mechanical and electrical (partial)
- **Connectors:** PicoBlade standard (Molex)
- **Programming Interface:** JTAG/SWD (ARM standard)

### Licensing

- **Firmware:** GPLv3
- **Hardware:** CERN Open Hardware License v2.0
- **Documentation:** CC BY-SA 4.0

---

## 10. Conclusion

SLCam provides a comprehensive image acquisition system for nanosatellite missions with the following key capabilities:

- High-resolution image capture (2MP)
- Non-volatile storage (16 MB)
- Real-time task scheduling
- Multi-protocol communication (UART, CAN, I2C, SPI)
- Spacecraft bus integration
- Modular and extensible architecture

The system is currently in development with core infrastructure complete and sensor integration underway. Future enhancements will add advanced image processing, autonomous operation, and improved fault tolerance.

---

**Document Version:** 1.0
**Last Updated:** 2025-11-18
**Author:** SLCam Development Team
