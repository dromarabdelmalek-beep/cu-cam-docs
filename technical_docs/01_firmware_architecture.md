# SLCam Firmware Architecture

## Overview

This document describes the software architecture of the SLCam firmware, including the layered structure, component organization, module interactions, and design patterns used throughout the system.

**Target Platform:** STM32F103C8T6 (ARM Cortex-M3)
**RTOS:** FreeRTOS v10.5.1
**HAL:** libopencm3
**Version:** 0.2.9

---

## 1. Architectural Overview

### 1.1 Layered Architecture

The SLCam firmware follows a **layered architecture** with clear separation of concerns:

```
┌─────────────────────────────────────────────────────────────┐
│                   APPLICATION LAYER                         │
│  ┌─────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │   Startup   │  │  Heartbeat   │  │   (Future    │      │
│  │    Task     │  │     Task     │  │    Tasks)    │      │
│  └─────────────┘  └──────────────┘  └──────────────┘      │
└─────────────────────────────────────────────────────────────┘
                            ▲
                            │ Task API
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                  SERVICES & DRIVERS LAYER                   │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐   │
│  │  OV2640  │  │ W25Q128  │  │   UART   │  │   CAN    │   │
│  │  Driver  │  │  Driver  │  │  Driver  │  │  Driver  │   │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘   │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐   │
│  │   I2C    │  │   SPI    │  │  SysLog  │  │   GPIO   │   │
│  │  Driver  │  │  Driver  │  │  System  │  │  Control │   │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘   │
└─────────────────────────────────────────────────────────────┘
                            ▲
                            │ HAL API
                            ▼
┌─────────────────────────────────────────────────────────────┐
│           HARDWARE ABSTRACTION LAYER (libopencm3)           │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐   │
│  │   RCC    │  │   GPIO   │  │  USART   │  │   CAN    │   │
│  │ (Clocks) │  │  Control │  │   HAL    │  │   HAL    │   │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘   │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐   │
│  │   I2C    │  │   SPI    │  │  NVIC    │  │  SysTick │   │
│  │   HAL    │  │   HAL    │  │  (IRQ)   │  │  Timer   │   │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘   │
└─────────────────────────────────────────────────────────────┘
                            ▲
                            │ CMSIS/Register Access
                            ▼
┌─────────────────────────────────────────────────────────────┐
│              REAL-TIME OPERATING SYSTEM (FreeRTOS)          │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐   │
│  │ Scheduler│  │  Memory  │  │   IPC    │  │   Time   │   │
│  │  Kernel  │  │  Manager │  │ (Queues) │  │  Manager │   │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘   │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐   │
│  │  Event   │  │Semaphores│  │  Hooks   │  │   Idle   │   │
│  │  Groups  │  │          │  │          │  │   Task   │   │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘   │
└─────────────────────────────────────────────────────────────┘
                            ▲
                            │ ARM CMSIS
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                STM32F103C8T6 HARDWARE                       │
│  ARM Cortex-M3 │ 72 MHz │ 64KB Flash │ 20KB RAM            │
│  Peripherals: GPIO, USART, CAN, I2C, SPI, Timers, etc.     │
└─────────────────────────────────────────────────────────────┘
```

---

### 1.2 Key Design Principles

1. **Separation of Concerns:** Each layer has well-defined responsibilities
2. **Hardware Abstraction:** Application code is independent of hardware details
3. **Modularity:** Components are loosely coupled and independently testable
4. **Real-Time Constraints:** FreeRTOS ensures deterministic task execution
5. **Resource Efficiency:** Optimized for limited RAM (20 KB) and Flash (64 KB)
6. **Portability:** HAL abstraction allows porting to different microcontrollers

---

## 2. Directory Structure

```
firmware/
├── main.c                      # Entry point, system initialization
├── version.h                   # Firmware version information
├── stm32f103c8t6.ld           # Linker script (memory layout)
├── crt.s                       # Cortex-M3 startup assembly
│
├── config/                     # Configuration headers
│   ├── config.h               # Feature flags, compile-time options
│   ├── FreeRTOSConfig.h       # FreeRTOS configuration
│   └── errno.h                # Custom error code definitions
│
├── tasks/                      # FreeRTOS task implementations
│   ├── tasks.c/.h             # Task creation and management
│   ├── startup.c/.h           # System initialization task
│   └── heartbeat.c/.h         # LED heartbeat task
│
├── drivers/                    # Device drivers
│   ├── ov2640/                # Camera sensor driver (stub)
│   │   ├── ov2640.c/.h
│   │   └── ov2640_regs.h      # Register definitions
│   ├── w25qxx/                # Flash memory driver (library)
│   │   ├── w25qxx.c/.h
│   │   └── w25qxx_regs.h
│   ├── uart/                  # UART driver
│   │   ├── uart.c/.h
│   │   └── uart_config.h
│   ├── i2c/                   # I2C driver (stub)
│   │   └── i2c.c/.h
│   ├── can/                   # CAN bus driver
│   │   └── can.c/.h
│   └── spi/                   # SPI driver (stub)
│       └── spi.c/.h
│
├── system/                     # System-level functionality
│   ├── system.c/.h            # Clock and peripheral init
│   ├── sys_log/               # Logging system
│   │   └── sys_log.c/.h
│   └── hooks.c                # FreeRTOS hook implementations
│
├── hal/                        # Hardware Abstraction Layer (libopencm3)
│   ├── lib/                   # Compiled library archives
│   ├── include/               # libopencm3 headers
│   ├── ld/                    # Linker script templates
│   └── mk/                    # Build system makefiles
│
├── os/                         # FreeRTOS kernel source
│   ├── include/               # FreeRTOS headers
│   │   ├── FreeRTOS.h
│   │   ├── task.h
│   │   ├── queue.h
│   │   ├── semphr.h
│   │   └── event_groups.h
│   ├── portable/              # Port-specific code
│   │   └── GCC/ARM_CM3/       # Cortex-M3 port
│   ├── tasks.c                # Task scheduler
│   ├── queue.c                # Queue implementation
│   ├── list.c                 # Linked list
│   ├── timers.c               # Software timers
│   └── event_groups.c         # Event synchronization
│
└── libs/                       # Third-party libraries
    ├── libcsp-1.6/            # CubeSat Space Protocol
    ├── containers/            # Custom data structures
    │   ├── buffer.c/.h        # Circular buffer
    │   └── queue.c/.h         # Queue implementation
    └── jsmn-1.1.0/            # JSON parser
```

---

## 3. Module Descriptions

### 3.1 Application Layer

#### 3.1.1 Main Entry Point (`main.c`)

**Purpose:** Firmware entry point and system orchestration.

**Location:** `/firmware/main.c`

**Responsibilities:**
- Initialize system clocks (72 MHz PLL)
- Create FreeRTOS tasks
- Start FreeRTOS scheduler
- Never returns (scheduler runs forever)

**Key Functions:**
```c
int main(void)
{
    // Initialize 72 MHz system clock
    system_init_clocks();

    // Create application tasks
    create_tasks();

    // Start FreeRTOS scheduler (never returns)
    vTaskStartScheduler();

    // Should never reach here
    while (1);
}
```

**Initialization Flow:**
```
Power-On Reset
    │
    ├─> Reset Handler (crt.s)
    │   ├─> Initialize .data section (copy from Flash to RAM)
    │   ├─> Zero .bss section
    │   └─> Call main()
    │
    ├─> system_init_clocks()
    │   ├─> Configure 8 MHz external crystal
    │   ├─> Set PLL multiplier to 9x (72 MHz)
    │   ├─> Configure flash wait states
    │   └─> Switch to PLL as system clock
    │
    ├─> create_tasks()
    │   ├─> xTaskCreate(vTaskStartup, ...)   [Priority 5]
    │   └─> xTaskCreate(vTaskHeartbeat, ...) [Priority 1]
    │
    └─> vTaskStartScheduler()
        ├─> Create Idle Task (Priority 0)
        ├─> Initialize tick timer (1 kHz)
        ├─> Start first task (Startup - highest priority)
        └─> Enter scheduler loop [NEVER RETURNS]
```

---

#### 3.1.2 Tasks Module (`tasks/`)

**Purpose:** FreeRTOS task definitions and lifecycle management.

**Location:** `/firmware/tasks/`

##### Startup Task (`startup.c/.h`)

**Purpose:** One-shot initialization of all subsystems.

**Priority:** 5 (highest)
**Stack Size:** 500 bytes

**Execution Flow:**
```c
void vTaskStartup(void *pvParameters)
{
    // Initialize logging
    sys_log_init();
    sys_log_print_msg("SLCam Firmware v0.2.9");

    // Print FreeRTOS version
    sys_log_print_msg("FreeRTOS v10.5.1");

    // Initialize peripherals
    // (TODO: Add peripheral init calls here)

    // Signal completion
    xEventGroupSetBits(task_startup_status, TASK_STARTUP_DONE);

    // Suspend self (task no longer needed)
    vTaskSuspend(NULL);
}
```

**Synchronization:**
- Uses event group: `task_startup_status`
- Sets bit: `TASK_STARTUP_DONE` when complete
- Other tasks can wait for initialization: `xEventGroupWaitBits(...)`

##### Heartbeat Task (`heartbeat.c/.h`)

**Purpose:** Periodic LED toggle for visual health indication.

**Priority:** 1 (low)
**Stack Size:** 128 bytes
**Period:** 500 ms

**Execution Flow:**
```c
void vTaskHeartbeat(void *pvParameters)
{
    // Configure GPIO13 (LED)
    rcc_periph_clock_enable(RCC_GPIOC);
    gpio_set_mode(GPIOC, GPIO_MODE_OUTPUT_2_MHZ,
                  GPIO_CNF_OUTPUT_PUSHPULL, GPIO13);

    TickType_t last_wake = xTaskGetTickCount();

    while (1) {
        // Toggle LED
        gpio_toggle(GPIOC, GPIO13);

        // Delay until next period (500 ms)
        vTaskDelayUntil(&last_wake, pdMS_TO_TICKS(500));
    }
}
```

---

### 3.2 Services & Drivers Layer

#### 3.2.1 UART Driver (`drivers/uart/`)

**Purpose:** Serial communication for debugging and telemetry.

**Status:** UART1 fully implemented, UART2-5 stub.

**API Functions:**

```c
// Initialize UART port
int8_t uart_init(uart_port_t port, uart_config_t config);

// Write data
int uart_write(uart_port_t port, uint8_t *data, uint16_t size);

// Read data (non-blocking)
int uart_read(uart_port_t port, uint8_t *data, uint16_t size);

// Get number of bytes available in RX buffer
uint16_t uart_bytes_available(uart_port_t port);
```

**Configuration Structure:**
```c
typedef struct {
    uint32_t baudrate;           // 9600, 115200, etc.
    uint32_t data_bits;          // 8 or 9
    uint32_t stop_bits;          // UART_STOPBITS_1, _2, etc.
    uint32_t parity;             // UART_PARITY_NONE, ODD, EVEN
    uint32_t flow_control;       // NONE, RTS, CTS, RTS_CTS
    uint32_t mode;               // TX_ONLY, RX_ONLY, TX_RX
} uart_config_t;
```

**Implementation Details:**
- **TX Mode:** Blocking/polling (waits until USART_SR_TXE set)
- **RX Mode:** Interrupt-driven with circular buffer (256 bytes)
- **IRQ Handler:** Reads data on USART_SR_RXNE interrupt
- **Thread-Safe:** Uses FreeRTOS critical sections

**UART1 Pin Configuration:**
```c
gpio_set_mode(GPIOA, GPIO_MODE_OUTPUT_50_MHZ,
              GPIO_CNF_OUTPUT_ALTFN_PUSHPULL, GPIO9);  // TX
gpio_set_mode(GPIOA, GPIO_MODE_INPUT,
              GPIO_CNF_INPUT_PULL_UPDOWN, GPIO10);     // RX
```

**File:** `/firmware/drivers/uart/uart.c`

---

#### 3.2.2 CAN Driver (`drivers/can/`)

**Purpose:** Spacecraft bus communication.

**Status:** Initialization implemented, message handling in progress.

**API Functions:**

```c
// Initialize CAN port with bit timing
int8_t can_init(can_port_t port, can_config_t config);

// Send CAN message
int8_t can_send(can_port_t port, can_message_t *msg);

// Receive CAN message (non-blocking)
int8_t can_receive(can_port_t port, can_message_t *msg);

// Set message filter
int8_t can_set_filter(can_port_t port, uint16_t id, uint16_t mask);
```

**Configuration:**
```c
typedef struct {
    uint32_t bitrate;            // 125k, 250k, 500k, 1000k bps
    bool loopback;               // Enable loopback mode
    bool silent;                 // Silent mode (listen only)
} can_config_t;
```

**Message Structure:**
```c
typedef struct {
    uint16_t id;                 // 11-bit identifier
    uint8_t data[8];             // Payload (up to 8 bytes)
    uint8_t dlc;                 // Data length code (0-8)
    bool rtr;                    // Remote transmission request
    uint32_t timestamp;          // RX timestamp (optional)
} can_message_t;
```

**Bit Timing Calculation (500 kbps @ 72 MHz):**
```c
// Target: 500 kbps
// APB1 Clock: 36 MHz (72 MHz / 2)
// Prescaler: 4
// Time quantum: 4 * (1/36MHz) = 111 ns
// Bit time: 1/500kHz = 2000 ns
// TQ per bit: 2000ns / 111ns = 18 TQ
// Segments: SYNC(1) + BS1(13) + BS2(4) = 18 TQ
```

**File:** `/firmware/drivers/can/can.c`

---

#### 3.2.3 I2C Driver (`drivers/i2c/`)

**Purpose:** Sensor configuration and low-speed device communication.

**Status:** Stub implementation.

**API Functions:**

```c
// Initialize I2C port
int8_t i2c_init(i2c_port_t port, i2c_config_t config);

// Write data to slave device
int8_t i2c_write(i2c_port_t port, uint8_t slave_addr,
                 uint8_t *data, uint16_t size);

// Read data from slave device
int8_t i2c_read(i2c_port_t port, uint8_t slave_addr,
                uint8_t *data, uint16_t size);

// Write register, then read data (common pattern)
int8_t i2c_write_read(i2c_port_t port, uint8_t slave_addr,
                      uint8_t *wr_data, uint16_t wr_size,
                      uint8_t *rd_data, uint16_t rd_size);
```

**Configuration:**
```c
typedef struct {
    uint32_t speed;              // 100000 (100kHz) or 400000 (400kHz)
    uint16_t timeout;            // Bus timeout in cycles
} i2c_config_t;
```

**File:** `/firmware/drivers/i2c/i2c.c`

---

#### 3.2.4 OV2640 Camera Driver (`drivers/ov2640/`)

**Purpose:** Image sensor control and data acquisition.

**Status:** Stub implementation.

**Planned API:**

```c
// Initialize camera sensor
int8_t ov2640_init(void);

// Set image resolution
int8_t ov2640_set_resolution(ov2640_resolution_t res);

// Set image format (RGB565, JPEG, etc.)
int8_t ov2640_set_format(ov2640_format_t fmt);

// Capture single frame
int8_t ov2640_capture(uint8_t *buffer, uint32_t *size);

// Set exposure, gain, etc.
int8_t ov2640_set_exposure(uint16_t value);
```

**Register Definitions:** `/firmware/drivers/ov2640/ov2640_regs.h`

**File:** `/firmware/drivers/ov2640/ov2640.c`

---

#### 3.2.5 W25Q128 Flash Driver (`drivers/w25qxx/`)

**Purpose:** Non-volatile image and data storage.

**Status:** External library integrated, needs application integration.

**API Functions:**

```c
// Initialize flash memory
uint8_t W25qxx_Init(void);

// Erase sector (4 KB)
void W25qxx_EraseSector(uint32_t sector_addr);

// Erase block (64 KB)
void W25qxx_EraseBlock(uint32_t block_addr);

// Write page (up to 256 bytes)
void W25qxx_WritePage(uint8_t *data, uint32_t addr, uint32_t size);

// Read data
void W25qxx_ReadBytes(uint8_t *data, uint32_t addr, uint32_t size);

// Get unique ID
void W25qxx_ReadUniqID(uint8_t *id);
```

**Memory Organization:**
- **Total Size:** 16 MB (128 Mbit)
- **Sectors:** 4096 sectors × 4 KB each
- **Blocks:** 256 blocks × 64 KB each
- **Pages:** 65536 pages × 256 bytes each
- **Erase Unit:** Sector (4 KB) or Block (64 KB)
- **Write Unit:** Page (256 bytes max)

**File:** `/firmware/drivers/w25qxx/w25qxx.c`

---

#### 3.2.6 System Logging (`system/sys_log/`)

**Purpose:** Debug output and diagnostic messaging.

**Status:** Fully implemented.

**API Functions:**

```c
// Initialize logging system (configures UART1)
void sys_log_init(void);

// Print formatted message
void sys_log_print_msg(const char *msg);

// Print formatted message with variable arguments
void sys_log_print_log(const char *format, ...);

// Print hexadecimal dump
void sys_log_print_hex(uint8_t *data, uint16_t size);
```

**Implementation:**
- Uses UART1 for output
- Default baud rate: 115200
- Output format: Plain text with optional timestamps
- Thread-safe (uses mutex for concurrent access)

**Example Usage:**
```c
sys_log_init();
sys_log_print_msg("System initialized");
sys_log_print_log("Temperature: %d C", temperature);
```

**File:** `/firmware/system/sys_log/sys_log.c`

---

### 3.3 Hardware Abstraction Layer (libopencm3)

**Purpose:** Portable hardware access without direct register manipulation.

**Library:** libopencm3 (open-source alternative to ST HAL)

**Key Modules:**

#### 3.3.1 RCC (Reset and Clock Control)

**Purpose:** System clock management.

**Functions:**
```c
rcc_clock_setup_pll(&rcc_hse_configs[RCC_CLOCK_HSE8_72MHZ]);
rcc_periph_clock_enable(RCC_GPIOA);
rcc_periph_reset_pulse(RST_USART1);
```

**Clock Tree:**
```
HSE (8 MHz) → PLL (×9) → SYSCLK (72 MHz)
    │
    ├─> AHB (÷1) → 72 MHz → Cortex-M3, DMA, Flash
    │
    ├─> APB1 (÷2) → 36 MHz → USART2-5, I2C, CAN, Timers
    │
    └─> APB2 (÷1) → 72 MHz → USART1, ADC, SPI1, Timers
```

#### 3.3.2 GPIO (General Purpose I/O)

**Functions:**
```c
gpio_set_mode(GPIOA, GPIO_MODE_OUTPUT_50_MHZ,
              GPIO_CNF_OUTPUT_PUSHPULL, GPIO9);
gpio_set(GPIOC, GPIO13);
gpio_clear(GPIOC, GPIO13);
gpio_toggle(GPIOC, GPIO13);
uint16_t value = gpio_get(GPIOA, GPIO10);
```

#### 3.3.3 USART (Serial Communication)

**Functions:**
```c
usart_set_baudrate(USART1, 115200);
usart_set_databits(USART1, 8);
usart_set_stopbits(USART1, USART_STOPBITS_1);
usart_set_parity(USART1, USART_PARITY_NONE);
usart_set_mode(USART1, USART_MODE_TX_RX);
usart_enable(USART1);
usart_send_blocking(USART1, 'A');
uint16_t data = usart_recv_blocking(USART1);
```

#### 3.3.4 CAN (Controller Area Network)

**Functions:**
```c
can_init(CAN1, false, true, false, false, false, false);
can_filter_id_mask_32bit_init(0, id, mask, 0, true);
can_transmit(CAN1, id, false, false, dlc, data);
can_receive(CAN1, 0, true, &msg);
```

**Location:** `/firmware/hal/`

---

### 3.4 Real-Time Operating System (FreeRTOS)

**Version:** 10.5.1
**Port:** ARM Cortex-M3

**Key Configuration (FreeRTOSConfig.h):**

```c
#define configCPU_CLOCK_HZ              72000000   // 72 MHz
#define configTICK_RATE_HZ              1000       // 1 kHz (1 ms tick)
#define configMAX_PRIORITIES            5
#define configMINIMAL_STACK_SIZE        150        // bytes
#define configTOTAL_HEAP_SIZE           (17 * 1024) // 17 KB
#define configUSE_PREEMPTION            1          // Preemptive
#define configUSE_IDLE_HOOK             1
#define configUSE_TICK_HOOK             0
#define configUSE_16_BIT_TICKS          0          // 32-bit ticks
#define configCHECK_FOR_STACK_OVERFLOW  2          // Method 2
```

**Memory Allocation:**
- **Heap:** 17 KB (from 20 KB total RAM)
- **Reserved:** 3 KB for stack and global variables
- **Allocation Scheme:** heap_1 (static allocation only, no free)

**Scheduler Behavior:**
- **Type:** Preemptive priority-based
- **Context Switch:** PendSV interrupt
- **Tick Interrupt:** SysTick timer @ 1 kHz
- **Idle Task:** Automatically created (priority 0)
- **Tick Suppression:** Not used (no low-power mode yet)

**Key API Functions Used:**

```c
// Task creation
BaseType_t xTaskCreate(TaskFunction_t, const char *name,
                       uint16_t stack, void *params,
                       UBaseType_t priority, TaskHandle_t *handle);

// Task control
void vTaskDelay(TickType_t ticks);
void vTaskDelayUntil(TickType_t *last_wake, TickType_t period);
void vTaskSuspend(TaskHandle_t task);
void vTaskResume(TaskHandle_t task);

// Synchronization
EventGroupHandle_t xEventGroupCreate(void);
EventBits_t xEventGroupSetBits(EventGroupHandle_t, EventBits_t);
EventBits_t xEventGroupWaitBits(EventGroupHandle_t, EventBits_t, ...);

// Scheduler
void vTaskStartScheduler(void);
TickType_t xTaskGetTickCount(void);
```

**Hooks Implemented:**

```c
// Called when stack overflow detected
void vApplicationStackOverflowHook(TaskHandle_t task, char *name);

// Called when allocation fails
void vApplicationMallocFailedHook(void);

// Called every idle task iteration
void vApplicationIdleHook(void);
```

**File:** `/firmware/os/`

---

## 4. Data Flow Between Modules

### 4.1 Initialization Sequence

```
main()
  │
  ├─> system_init_clocks()
  │   └─> libopencm3: rcc_clock_setup_pll()
  │
  ├─> create_tasks()
  │   ├─> xTaskCreate(vTaskStartup, ...)
  │   └─> xTaskCreate(vTaskHeartbeat, ...)
  │
  └─> vTaskStartScheduler() [NEVER RETURNS]
      │
      ├─> [Scheduler Loop]
      │   │
      │   ├─> vTaskStartup() [Priority 5 - runs first]
      │   │   ├─> sys_log_init() → uart_init(UART1, ...)
      │   │   ├─> sys_log_print_msg("SLCam v0.2.9")
      │   │   ├─> [TODO: Initialize peripherals]
      │   │   ├─> xEventGroupSetBits(TASK_STARTUP_DONE)
      │   │   └─> vTaskSuspend(NULL) [Task ends]
      │   │
      │   └─> vTaskHeartbeat() [Priority 1 - runs periodically]
      │       ├─> gpio_toggle(GPIOC, GPIO13) [Every 500 ms]
      │       └─> vTaskDelayUntil(...)
      │
      └─> [Idle Task runs when no tasks ready]
```

---

### 4.2 Communication Flow Example (Future: Image Capture)

```
Ground Station
    │
    ├─> CAN Message: {id: 0x100, cmd: CAPTURE_IMAGE}
    │
    ▼
CAN RX ISR (USB_LP_CAN_RX0_IRQHandler)
    │
    ├─> can_receive(CAN1, msg)
    ├─> Parse command
    └─> xQueueSendFromISR(cmd_queue, msg)
        │
        ▼
Command Handler Task (Future)
    │
    ├─> xQueueReceive(cmd_queue, &msg)
    ├─> Validate command
    └─> xTaskNotifyGive(image_capture_task)
        │
        ▼
Image Capture Task (Future)
    │
    ├─> ulTaskNotifyTake(true, timeout)
    ├─> ov2640_init()
    ├─> ov2640_set_resolution(RES_1600x1200)
    ├─> ov2640_capture(buffer, &size)
    │   │
    │   └─> SPI1 Transfer (camera → MCU buffer)
    │
    ├─> W25qxx_WritePage(buffer, addr, size)
    │   │
    │   └─> SPI2 Transfer (MCU → flash memory)
    │
    ├─> Prepare metadata (timestamp, address, size)
    └─> can_send(CAN1, {id: 0x101, status: SUCCESS})
        │
        ▼
Ground Station receives confirmation
```

---

## 5. Build System

### 5.1 Makefile Structure

**Top-Level Makefile:** `/firmware/Makefile`

**Key Targets:**

```makefile
all:        # Build firmware (slcam.elf, slcam.bin)
clean:      # Remove build artifacts
flash:      # Flash firmware to MCU via st-link
debug:      # Start GDB debug session
size:       # Display memory usage
```

**Build Process:**

```
Source Files (.c)
    │
    ├─> Preprocessor (gcc -E)
    │
    ├─> Compiler (arm-none-eabi-gcc -c)
    │   ├─> -mcpu=cortex-m3
    │   ├─> -mthumb
    │   ├─> -Os (optimize for size)
    │   └─> -g3 (debug symbols)
    │
    ├─> Object Files (.o)
    │
    ├─> Linker (arm-none-eabi-ld)
    │   ├─> Linker script: stm32f103c8t6.ld
    │   ├─> Link libopencm3_stm32f1.a
    │   └─> Link FreeRTOS objects
    │
    └─> Output Files
        ├─> slcam.elf (debug symbols, loadable)
        ├─> slcam.bin (raw binary for flashing)
        └─> slcam.map (memory map)
```

**Compiler Flags:**

```makefile
CFLAGS = -mcpu=cortex-m3 -mthumb -Os -g3 -Wall -Wextra \
         -ffunction-sections -fdata-sections \
         -I./config -I./os/include -I./hal/include \
         -DSTM32F1

LDFLAGS = -T stm32f103c8t6.ld -nostartfiles \
          -Wl,--gc-sections -Wl,-Map=slcam.map
```

---

### 5.2 Linker Script

**File:** `/firmware/stm32f103c8t6.ld`

**Memory Layout:**

```
MEMORY
{
    FLASH (rx)  : ORIGIN = 0x08000000, LENGTH = 64K
    RAM (rwx)   : ORIGIN = 0x20000000, LENGTH = 20K
}

SECTIONS
{
    .text :         # Code and read-only data → FLASH
    {
        *(.vectors)         # Interrupt vector table
        *(.text*)           # Code
        *(.rodata*)         # Constants
    } > FLASH

    .data :         # Initialized data → RAM (copied from FLASH)
    {
        *(.data*)
    } > RAM AT > FLASH

    .bss :          # Uninitialized data → RAM (zeroed at startup)
    {
        *(.bss*)
    } > RAM

    .heap :         # FreeRTOS heap
    {
        . = ALIGN(4);
        _heap_start = .;
        . = . + 17K;  # 17 KB heap
        _heap_end = .;
    } > RAM

    .stack :        # Main stack (before scheduler)
    {
        . = ALIGN(8);
        _stack_start = .;
        . = . + 1K;   # 1 KB stack
        _stack_end = .;
    } > RAM
}
```

---

## 6. Interrupt Handling

### 6.1 Interrupt Vector Table

**Defined in:** `/firmware/crt.s` (assembly startup code)

**Key Interrupts Used:**

| Interrupt | IRQ Number | Handler Function | Purpose |
|-----------|------------|------------------|---------|
| SysTick | 15 | `xPortSysTickHandler` | FreeRTOS tick (1 kHz) |
| PendSV | 14 | `xPortPendSVHandler` | FreeRTOS context switch |
| SVCall | 11 | `vPortSVCHandler` | FreeRTOS system calls |
| USART1 | 37 | `usart1_isr` | UART RX interrupt |
| USB_LP_CAN_RX0 | 20 | `can_rx0_isr` | CAN RX FIFO0 |
| USB_HP_CAN_TX | 19 | (Not used yet) | CAN TX |

---

### 6.2 Interrupt Priorities

**NVIC (Nested Vectored Interrupt Controller):**

FreeRTOS configures interrupt priorities to ensure kernel integrity:

```c
// Priority grouping: 4 bits for preemption, 0 for sub-priority
#define configPRIO_BITS 4

// Kernel interrupt priority (lowest priority for kernel services)
#define configKERNEL_INTERRUPT_PRIORITY  (15 << 4)  // Lowest

// Max syscall priority (interrupts above this cannot call FreeRTOS API)
#define configMAX_SYSCALL_INTERRUPT_PRIORITY (5 << 4)
```

**Rules:**
- Interrupts with priority < `configMAX_SYSCALL` can call FreeRTOS `FromISR` functions
- Interrupts with priority ≥ `configMAX_SYSCALL` cannot use FreeRTOS API (unsafe)
- SysTick, PendSV, SVCall use lowest priority for kernel integrity

---

## 7. Memory Management

### 7.1 Memory Map

```
0x08000000  ┌─────────────────────┐
            │  Interrupt Vectors  │  1 KB
0x08000400  ├─────────────────────┤
            │   .text (Code)      │
            │                     │
            │  FreeRTOS Kernel    │
            │  libopencm3 HAL     │
            │  Application Code   │
            │  Drivers            │
            │                     │  ~40 KB used
0x0800A000  ├─────────────────────┤
            │                     │
            │   Free Flash        │
            │                     │  ~24 KB available
0x08010000  └─────────────────────┘

0x20000000  ┌─────────────────────┐
            │  .data (Init Data)  │  ~1 KB
0x20000400  ├─────────────────────┤
            │  .bss (Zero Data)   │  ~1 KB
0x20000800  ├─────────────────────┤
            │  Main Stack         │  1 KB (before RTOS)
0x20000C00  ├─────────────────────┤
            │                     │
            │  FreeRTOS Heap      │  17 KB
            │  (Task Stacks,      │
            │   Queues, etc.)     │
            │                     │
0x20004FC0  └─────────────────────┘
0x20005000  End of RAM
```

---

### 7.2 FreeRTOS Heap Management

**Heap Size:** 17 KB (17408 bytes)

**Allocation Scheme:** heap_1 (static only, no deallocation)

**Heap Usage:**

| Component | Size | Notes |
|-----------|------|-------|
| Startup Task Stack | 500 bytes | Priority 5 |
| Heartbeat Task Stack | 128 bytes | Priority 1 |
| Idle Task Stack | 150 bytes | Priority 0 (auto-created) |
| Task Control Blocks (TCB) | ~200 bytes | 3 tasks × ~70 bytes |
| Event Group (startup_status) | ~24 bytes | Synchronization |
| **Total Used** | **~1000 bytes** | ~6% of heap |
| **Available** | **~16 KB** | For future tasks/queues |

**Constraints:**
- No dynamic memory deallocation (heap_1)
- Once allocated, memory is never freed
- Suitable for static task creation pattern
- Prevents heap fragmentation

---

## 8. Error Handling

### 8.1 Error Codes

**Defined in:** `/firmware/config/errno.h`

**Standard Return Values:**

```c
#define SUCCESS              0
#define ERROR_INVALID_PARAM -1
#define ERROR_TIMEOUT       -2
#define ERROR_NOT_READY     -3
#define ERROR_BUSY          -4
#define ERROR_HW_FAULT      -5
```

---

### 8.2 FreeRTOS Hooks

**Stack Overflow Detection:**

```c
void vApplicationStackOverflowHook(TaskHandle_t task, char *name)
{
    sys_log_print_log("FATAL: Stack overflow in task: %s", name);
    // Halt system
    while (1);
}
```

**Malloc Failed Hook:**

```c
void vApplicationMallocFailedHook(void)
{
    sys_log_print_msg("FATAL: Heap allocation failed");
    while (1);
}
```

**File:** `/firmware/system/hooks.c`

---

## 9. Porting Guide

### 9.1 Adding a New Task

1. **Create task source file:** `/firmware/tasks/my_task.c`

```c
#include "FreeRTOS.h"
#include "task.h"

void vTaskMyTask(void *pvParameters)
{
    // Initialization

    while (1) {
        // Task work

        // Delay
        vTaskDelay(pdMS_TO_TICKS(1000));
    }
}
```

2. **Add to tasks.h:**

```c
void vTaskMyTask(void *pvParameters);
```

3. **Create task in `tasks.c`:**

```c
xTaskCreate(vTaskMyTask, "MyTask", 256, NULL, 2, NULL);
```

4. **Adjust priorities if needed:**

| Priority | Purpose |
|----------|---------|
| 5 | Initialization tasks |
| 4 | High-priority real-time tasks |
| 3 | Medium-priority tasks |
| 2 | Normal tasks |
| 1 | Background tasks |
| 0 | Idle task (automatic) |

---

### 9.2 Adding a New Driver

1. **Create driver directory:** `/firmware/drivers/my_device/`

2. **Create header file:** `my_device.h`

```c
#ifndef MY_DEVICE_H
#define MY_DEVICE_H

#include <stdint.h>

// Configuration structure
typedef struct {
    uint32_t param1;
    uint16_t param2;
} my_device_config_t;

// API functions
int8_t my_device_init(my_device_config_t config);
int8_t my_device_read(uint8_t *data, uint16_t size);
int8_t my_device_write(uint8_t *data, uint16_t size);

#endif // MY_DEVICE_H
```

3. **Implement in:** `my_device.c`

4. **Add to Makefile:**

```makefile
SOURCES += drivers/my_device/my_device.c
```

5. **Use in tasks:**

```c
#include "drivers/my_device/my_device.h"

void vTaskMyTask(void *pvParameters)
{
    my_device_config_t config = {.param1 = 100, .param2 = 50};
    my_device_init(config);

    uint8_t buffer[64];
    my_device_read(buffer, sizeof(buffer));
}
```

---

## 10. Future Architecture Enhancements

### 10.1 Planned Additions

1. **Image Processing Task** (Priority 3)
   - Compression
   - Thumbnail generation
   - Quality assessment

2. **Command Handler Task** (Priority 4)
   - CAN message parsing
   - Command execution
   - Response generation

3. **Flash Management Task** (Priority 2)
   - Wear leveling
   - Bad block management
   - Storage optimization

4. **Telemetry Task** (Priority 2)
   - Periodic status reporting
   - Health monitoring
   - Temperature/power telemetry

5. **Watchdog Task** (Priority 5)
   - External watchdog kick
   - System health verification

---

## 11. References

- **STM32F103 Reference Manual:** RM0008
- **ARM Cortex-M3 Technical Reference Manual:** ARM DDI 0337
- **FreeRTOS Documentation:** https://www.freertos.org/
- **libopencm3 Documentation:** https://libopencm3.org/
- **SLCam Repository:** https://github.com/spacelab-ufsc/slcam

---

**Document Version:** 1.0
**Last Updated:** 2025-11-18
**Author:** SLCam Development Team
