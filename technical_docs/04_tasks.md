# SLCam FreeRTOS Tasks

## Overview

This document describes all FreeRTOS tasks in the SLCam firmware, including their responsibilities, priorities, timing requirements, and interactions. Understanding task design is essential for adding new functionality, optimizing performance, and debugging concurrency issues.

**Version:** 0.2.9
**RTOS:** FreeRTOS v10.5.1
**Target Platform:** STM32F103C8T6

---

## 1. Task Architecture Overview

### 1.1 Task Hierarchy

```
Priority Level 5 (Highest)
┌──────────────────────────────────────┐
│  Startup Task (vTaskStartup)        │
│  - One-shot initialization           │
│  - Suspends after completion         │
└──────────────────────────────────────┘

Priority Level 4
┌──────────────────────────────────────┐
│  Command Handler Task (Future)       │
│  - Process CAN commands              │
│  - High-priority response required   │
└──────────────────────────────────────┘

Priority Level 3
┌──────────────────────────────────────┐
│  Image Capture Task (Future)         │
│  - Control camera sensor             │
│  - Manage image storage              │
└──────────────────────────────────────┘

Priority Level 2
┌──────────────────────────────────────┐
│  Telemetry Task (Future)             │
│  - Periodic status reporting         │
│  - System health monitoring          │
└──────────────────────────────────────┘

Priority Level 1
┌──────────────────────────────────────┐
│  Heartbeat Task (vTaskHeartbeat)     │
│  - LED toggle for visual feedback    │
│  - Low-priority background task      │
└──────────────────────────────────────┘

Priority Level 0 (Lowest)
┌──────────────────────────────────────┐
│  Idle Task (FreeRTOS automatic)      │
│  - Runs when no other tasks ready    │
│  - Calls vApplicationIdleHook()      │
└──────────────────────────────────────┘
```

---

### 1.2 Task Scheduling Policy

**Scheduler Type:** Preemptive priority-based

**Key Characteristics:**
- Higher priority tasks preempt lower priority tasks
- Same priority tasks use round-robin (if configUSE_TIME_SLICING enabled)
- Tick rate: 1000 Hz (1 ms resolution)
- Context switch via PendSV interrupt

**Scheduling Example:**

```
Time ────────────────────────────────────────────────►

Startup Task (Priority 5):
[██████████████] DONE (suspended)

Heartbeat Task (Priority 1):
   │      │      │      │      │      │      │
   [500ms][500ms][500ms][500ms][500ms][500ms] ...

Idle Task (Priority 0):
   ██████░░██████░░██████░░██████░░██████░░██████ ...
        ↑        ↑        ↑
        Heartbeat runs (preempts idle)

Legend:
█ Task running
░ Task blocked/waiting
│ Periodic wakeup
```

---

## 2. Current Tasks (v0.2.9)

### 2.1 Startup Task

**Name:** `vTaskStartup`

**Priority:** 5 (Highest)

**Stack Size:** 500 bytes

**Type:** One-shot (runs once, then suspends itself)

**Source File:** `/firmware/tasks/startup.c`

---

#### 2.1.1 Responsibilities

1. **Initialize System Logging**
   - Configure UART1 for debug output
   - Set up logging system

2. **Display Firmware Information**
   - Print firmware version
   - Print FreeRTOS kernel version
   - Display build information

3. **Initialize Peripherals** (TODO in current version)
   - Initialize CAN bus
   - Initialize I2C interface
   - Initialize SPI interfaces
   - Initialize camera sensor
   - Initialize flash memory

4. **Perform Self-Tests** (Future)
   - Verify peripheral initialization
   - Test communication interfaces
   - Check sensor connectivity

5. **Signal Completion**
   - Set event group bit `TASK_STARTUP_DONE`
   - Other tasks can wait for this event before proceeding

6. **Suspend Self**
   - Task no longer needed after initialization
   - Frees up stack memory for other use

---

#### 2.1.2 Task Implementation

```c
void vTaskStartup(void *pvParameters)
{
    (void)pvParameters;  // Unused

    // Initialize logging system
    sys_log_init();

    // Print firmware version
    sys_log_print_msg("=====================================");
    sys_log_print_msg("SLCam Firmware v0.2.9");
    sys_log_print_msg("SpaceLab-UFSC Camera Payload");
    sys_log_print_msg("=====================================");

    // Print FreeRTOS version
    sys_log_print_msg("FreeRTOS Kernel v10.5.1");

    // TODO: Initialize peripherals
    // can_init(CAN_PORT_1, can_config);
    // i2c_init(I2C_PORT_0, i2c_config);
    // ov2640_init();
    // W25qxx_Init();

    // Report completion
    sys_log_print_msg("System initialization complete");

    // Signal completion event
    xEventGroupSetBits(task_startup_status, TASK_STARTUP_DONE);

    // Suspend self (no longer needed)
    sys_log_print_msg("Startup task suspending...");
    vTaskSuspend(NULL);

    // Never reached
}
```

---

#### 2.1.3 Synchronization

**Event Group:** `task_startup_status`

**Event Bit:** `TASK_STARTUP_DONE` (bit 0)

**Other tasks waiting for startup completion:**

```c
// Wait for startup task to complete (timeout: 2000 ms)
EventBits_t bits = xEventGroupWaitBits(
    task_startup_status,
    TASK_STARTUP_DONE,
    pdFALSE,  // Don't clear bit after waiting
    pdTRUE,   // Wait for all bits
    pdMS_TO_TICKS(2000)
);

if (bits & TASK_STARTUP_DONE) {
    // Startup complete, proceed with operation
} else {
    // Timeout - startup failed
    sys_log_print_msg("ERROR: Startup timeout");
}
```

---

#### 2.1.4 Execution Timeline

```
Time 0 ms:
    └─> Scheduler starts
        └─> Startup Task (highest priority) runs immediately

Time 10 ms:
    └─> sys_log_init() complete

Time 50 ms:
    └─> Version info printed

Time 100 ms:
    └─> Peripheral initialization (future)

Time 500 ms:
    └─> xEventGroupSetBits(TASK_STARTUP_DONE)

Time 510 ms:
    └─> vTaskSuspend(NULL)
    └─> Startup Task suspended forever

Time > 510 ms:
    └─> Lower priority tasks can now run
```

---

### 2.2 Heartbeat Task

**Name:** `vTaskHeartbeat`

**Priority:** 1 (Low)

**Stack Size:** 128 bytes

**Type:** Periodic (runs forever)

**Period:** 500 ms

**Source File:** `/firmware/tasks/heartbeat.c`

---

#### 2.2.1 Responsibilities

1. **Visual Health Indicator**
   - Toggle LED on GPIO13 (GPIOC)
   - Frequency: 2 Hz (500 ms period)

2. **System Alive Signal**
   - Proves scheduler is running
   - Proves system hasn't crashed or deadlocked

3. **Minimal CPU Usage**
   - Simple GPIO toggle
   - Spends most time in blocked state

---

#### 2.2.2 Task Implementation

```c
void vTaskHeartbeat(void *pvParameters)
{
    (void)pvParameters;  // Unused

    // Enable GPIOC clock
    rcc_periph_clock_enable(RCC_GPIOC);

    // Configure GPIO13 as output (LED)
    gpio_set_mode(GPIOC, GPIO_MODE_OUTPUT_2_MHZ,
                  GPIO_CNF_OUTPUT_PUSHPULL, GPIO13);

    // Initial tick count
    TickType_t last_wake_time = xTaskGetTickCount();

    // Periodic loop
    while (1) {
        // Toggle LED
        gpio_toggle(GPIOC, GPIO13);

        // Delay until next period (500 ms)
        // This puts task in BLOCKED state, allowing other tasks to run
        vTaskDelayUntil(&last_wake_time, pdMS_TO_TICKS(500));
    }
}
```

---

#### 2.2.3 Timing Analysis

**Period:** 500 ms = 500,000 μs

**Execution Time:** < 10 μs (GPIO toggle is very fast)

**CPU Utilization:** < 0.002%

**State Transitions:**

```
READY → RUNNING → BLOCKED → READY → RUNNING → ...
   ↑        ↑         ↑         ↑
   │        │         │         │
   │     10μs      500ms   Next period
```

---

#### 2.2.4 Task States

```
Task State Diagram:

         vTaskDelayUntil()
   ┌────────────────────────┐
   │                        │
   │                        ▼
BLOCKED ◄──────────── RUNNING
   │                        ▲
   │                        │
   │   Tick interrupt       │
   │   after 500 ticks      │
   │                        │
   └───────────► READY ─────┘
         Scheduler
```

---

### 2.3 Idle Task

**Name:** `prvIdleTask` (FreeRTOS internal)

**Priority:** 0 (Lowest)

**Stack Size:** 150 bytes (configMINIMAL_STACK_SIZE)

**Type:** Automatic (created by FreeRTOS kernel)

**Source:** FreeRTOS kernel (`tasks.c`)

---

#### 2.3.1 Responsibilities

1. **Run when no other tasks are ready**
   - Fills CPU idle time
   - Prevents CPU from halting

2. **Call Idle Hook**
   - Executes `vApplicationIdleHook()` every iteration
   - User-defined idle-time processing

3. **Task Cleanup** (if enabled)
   - Deletes tasks marked for deletion
   - Not used in SLCam (no dynamic task deletion)

---

#### 2.3.2 Idle Hook Implementation

**File:** `/firmware/system/hooks.c`

```c
void vApplicationIdleHook(void)
{
    // User-defined idle processing
    // WARNING: This runs at idle priority, can be preempted anytime

    // Future: Enter low-power mode
    // __WFI();  // Wait For Interrupt (sleep until next interrupt)

    // Current: Do nothing (default)
}
```

**Constraints:**
- Must NOT call blocking functions (vTaskDelay, etc.)
- Should complete quickly
- Ideal for low-power mode entry

---

## 3. Future Tasks (Planned)

### 3.1 Command Handler Task

**Name:** `vTaskCommandHandler` (Planned)

**Priority:** 4 (High)

**Stack Size:** 512 bytes (estimated)

**Type:** Event-driven

**Trigger:** CAN message received (via queue or task notification)

---

#### 3.1.1 Responsibilities

1. **Receive CAN Commands**
   - Monitor CAN RX queue
   - Parse incoming messages

2. **Validate Commands**
   - Check message format
   - Verify parameters

3. **Execute Commands**
   - Capture image
   - Download image
   - Update configuration
   - System diagnostics

4. **Send Responses**
   - Acknowledgments
   - Error codes
   - Status updates

---

#### 3.1.2 Planned Implementation

```c
void vTaskCommandHandler(void *pvParameters)
{
    can_message_t rx_msg;

    while (1) {
        // Wait for CAN message (blocks until message arrives)
        if (xQueueReceive(can_rx_queue, &rx_msg, portMAX_DELAY) == pdTRUE) {

            // Parse command
            switch (rx_msg.id) {
                case CMD_CAPTURE_IMAGE:
                    // Trigger image capture task
                    xTaskNotifyGive(image_capture_task_handle);
                    break;

                case CMD_DOWNLOAD_IMAGE:
                    // Start image download
                    // ... implementation ...
                    break;

                case CMD_GET_STATUS:
                    // Send telemetry
                    // ... implementation ...
                    break;

                default:
                    // Unknown command
                    sys_log_print_log("Unknown command: 0x%03X", rx_msg.id);
                    break;
            }

            // Send acknowledgment
            send_can_response(rx_msg.id, STATUS_OK);
        }
    }
}
```

---

### 3.2 Image Capture Task

**Name:** `vTaskImageCapture` (Planned)

**Priority:** 3 (Medium-High)

**Stack Size:** 1024 bytes (estimated, needs large stack for buffers)

**Type:** Event-driven

**Trigger:** Task notification from Command Handler

---

#### 3.2.1 Responsibilities

1. **Configure Camera Sensor**
   - Set resolution via I2C
   - Set exposure/gain parameters

2. **Capture Image**
   - Trigger sensor
   - Stream data via SPI1

3. **Buffer Management**
   - Use double buffering for streaming
   - Avoid RAM overflow

4. **Write to Flash**
   - Store image in W25Q128 via SPI2
   - Update metadata index

5. **Report Completion**
   - Send CAN message with metadata
   - Update system status

---

#### 3.2.2 Planned Implementation

```c
#define IMAGE_CHUNK_SIZE 4096  // 4 KB chunks

void vTaskImageCapture(void *pvParameters)
{
    uint8_t buffer_a[IMAGE_CHUNK_SIZE];
    uint8_t buffer_b[IMAGE_CHUNK_SIZE];
    uint32_t flash_addr = 0;

    while (1) {
        // Wait for capture command (blocks until notified)
        ulTaskNotifyTake(pdTRUE, portMAX_DELAY);

        sys_log_print_msg("Starting image capture...");

        // Configure camera
        ov2640_set_resolution(OV2640_RES_1600x1200);
        ov2640_set_format(OV2640_FORMAT_RGB565);

        // Trigger capture
        ov2640_trigger_capture();

        // Wait for image ready
        while (!ov2640_is_ready()) {
            vTaskDelay(pdMS_TO_TICKS(10));
        }

        // Stream image to flash using double buffering
        uint32_t total_size = 1600 * 1200 * 2;  // RGB565 = 2 bytes/pixel
        uint32_t bytes_transferred = 0;
        bool use_buffer_a = true;

        while (bytes_transferred < total_size) {
            uint32_t chunk_size = (total_size - bytes_transferred) > IMAGE_CHUNK_SIZE ?
                                  IMAGE_CHUNK_SIZE : (total_size - bytes_transferred);

            // Read chunk from camera via SPI1
            if (use_buffer_a) {
                ov2640_read_data(buffer_a, chunk_size);
                // While SPI2 writes buffer_a, SPI1 can fill buffer_b
            } else {
                ov2640_read_data(buffer_b, chunk_size);
            }

            // Write chunk to flash via SPI2
            W25qxx_WritePage(use_buffer_a ? buffer_a : buffer_b,
                             flash_addr, chunk_size);

            flash_addr += chunk_size;
            bytes_transferred += chunk_size;
            use_buffer_a = !use_buffer_a;

            // Yield to allow lower-priority tasks to run
            taskYIELD();
        }

        // Store metadata
        image_metadata_t metadata = {
            .image_id = get_next_image_id(),
            .flash_addr = flash_addr - total_size,
            .size = total_size,
            .timestamp = xTaskGetTickCount()
        };
        store_metadata(&metadata);

        // Send completion message via CAN
        send_image_complete_notification(&metadata);

        sys_log_print_msg("Image capture complete");
    }
}
```

---

### 3.3 Telemetry Task

**Name:** `vTaskTelemetry` (Planned)

**Priority:** 2 (Medium)

**Stack Size:** 256 bytes (estimated)

**Type:** Periodic

**Period:** 5000 ms (5 seconds)

---

#### 3.3.1 Responsibilities

1. **Collect System Status**
   - Free flash space
   - Image count
   - Task states (running, blocked, ready)
   - Error counters

2. **Read Sensors** (Future)
   - Internal temperature (ADC)
   - Supply voltage
   - Current consumption

3. **Format Telemetry Packet**
   - Encode data for CAN transmission
   - Compress if needed

4. **Transmit via CAN**
   - Send to spacecraft bus
   - Log to UART for debugging

---

#### 3.3.2 Planned Implementation

```c
void vTaskTelemetry(void *pvParameters)
{
    TickType_t last_wake_time = xTaskGetTickCount();

    while (1) {
        // Collect telemetry data
        telemetry_packet_t telem = {
            .timestamp = xTaskGetTickCount(),
            .free_flash = get_free_flash_space(),
            .image_count = get_image_count(),
            .temperature = read_temperature(),  // Future: ADC
            .voltage = read_voltage(),          // Future: ADC
            .error_count = get_error_count()
        };

        // Send via CAN
        send_telemetry_can(&telem);

        // Also log to UART for debugging
        sys_log_print_log("Telemetry: Images=%d, Flash=%d KB",
                          telem.image_count, telem.free_flash / 1024);

        // Delay until next period (5 seconds)
        vTaskDelayUntil(&last_wake_time, pdMS_TO_TICKS(5000));
    }
}
```

---

### 3.4 Watchdog Task

**Name:** `vTaskWatchdog` (Planned)

**Priority:** 5 (Highest)

**Stack Size:** 128 bytes (estimated)

**Type:** Periodic

**Period:** 100 ms

---

#### 3.4.1 Responsibilities

1. **Kick External Watchdog**
   - Toggle watchdog GPIO pin
   - Prevent system reset

2. **Monitor Task Health**
   - Check if tasks are responding
   - Detect deadlocks

3. **System Reset on Failure**
   - If critical task fails, reset system

---

## 4. Task Communication

### 4.1 Synchronization Primitives

#### 4.1.1 Event Groups

**Usage:** Signal task completion or system state

**Example:**

```c
// Create event group (in main or task creation)
EventGroupHandle_t task_startup_status = xEventGroupCreate();

// Startup task sets bit when complete
xEventGroupSetBits(task_startup_status, TASK_STARTUP_DONE);

// Other tasks wait for startup
xEventGroupWaitBits(task_startup_status, TASK_STARTUP_DONE,
                    pdFALSE, pdTRUE, pdMS_TO_TICKS(2000));
```

**Advantages:**
- Multiple tasks can wait for same event
- Lightweight (24 bytes per event group)

---

#### 4.1.2 Queues

**Usage:** Pass data between tasks

**Example:**

```c
// Create queue (holds 10 CAN messages)
QueueHandle_t can_rx_queue = xQueueCreate(10, sizeof(can_message_t));

// ISR pushes message to queue
xQueueSendFromISR(can_rx_queue, &msg, &xHigherPriorityTaskWoken);

// Task receives message
can_message_t rx_msg;
xQueueReceive(can_rx_queue, &rx_msg, portMAX_DELAY);
```

**Advantages:**
- Thread-safe FIFO
- Supports blocking reads/writes

---

#### 4.1.3 Task Notifications

**Usage:** Lightweight event signaling (alternative to semaphores/events)

**Example:**

```c
// Command handler notifies image capture task
xTaskNotifyGive(image_capture_task_handle);

// Image capture task waits for notification
ulTaskNotifyTake(pdTRUE, portMAX_DELAY);
```

**Advantages:**
- Zero memory overhead (uses task control block)
- Faster than queues
- Ideal for simple signaling

---

#### 4.1.4 Mutexes

**Usage:** Protect shared resources (e.g., SPI bus, flash memory)

**Example:**

```c
// Create mutex
SemaphoreHandle_t spi1_mutex = xSemaphoreCreateMutex();

// Task 1: Acquire mutex before using SPI1
if (xSemaphoreTake(spi1_mutex, pdMS_TO_TICKS(1000)) == pdTRUE) {
    // Use SPI1 safely
    ov2640_read_data(...);

    // Release mutex
    xSemaphoreGive(spi1_mutex);
}
```

**Advantages:**
- Priority inheritance (prevents priority inversion)
- Prevents race conditions

---

### 4.2 Task Interaction Diagram

```
┌─────────────────┐       Notification       ┌─────────────────┐
│ Command Handler ├──────────────────────────►│ Image Capture   │
│   Task (P4)     │                           │   Task (P3)     │
└────────┬────────┘                           └─────────┬───────┘
         │                                              │
         │ CAN RX Queue                                 │ Metadata Queue
         │                                              │
         ▼                                              ▼
┌─────────────────┐                           ┌─────────────────┐
│  CAN RX ISR     │                           │  Telemetry Task │
│                 │                           │    (P2)         │
└─────────────────┘                           └─────────────────┘
                                                       │
                                                       │ CAN TX
                                                       ▼
                                              ┌─────────────────┐
                                              │  CAN TX Driver  │
                                              └─────────────────┘
```

---

## 5. Task Creation and Management

### 5.1 Task Creation

**File:** `/firmware/tasks/tasks.c`

```c
void create_tasks(void)
{
    BaseType_t ret;

    // Create event group for startup synchronization
    task_startup_status = xEventGroupCreate();

    // Create Startup Task (Priority 5)
    ret = xTaskCreate(
        vTaskStartup,           // Task function
        "Startup",              // Task name (for debugging)
        500,                    // Stack size (bytes)
        NULL,                   // Task parameters
        5,                      // Priority
        NULL                    // Task handle (not needed)
    );
    if (ret != pdPASS) {
        // Handle error (out of heap memory)
        while (1);
    }

    // Create Heartbeat Task (Priority 1)
    ret = xTaskCreate(
        vTaskHeartbeat,
        "Heartbeat",
        128,
        NULL,
        1,
        NULL
    );
    if (ret != pdPASS) {
        while (1);
    }

    // Future: Create additional tasks here
}
```

---

### 5.2 Task Deletion (Not Used)

SLCam firmware uses static task allocation. Tasks are created at startup and run forever. Task deletion is not used to avoid heap fragmentation.

**If needed in future:**

```c
// Delete a task (only if absolutely necessary)
vTaskDelete(task_handle);  // task_handle = NULL to delete self
```

---

### 5.3 Task Suspension/Resumption

**Suspend:**

```c
vTaskSuspend(task_handle);  // task_handle = NULL to suspend self
```

**Resume:**

```c
vTaskResume(task_handle);  // From another task
xTaskResumeFromISR(task_handle);  // From ISR
```

**Use Case:**
- Startup task suspends itself after completion
- Debugging: Suspend tasks to isolate issues

---

## 6. Task Stack Usage

### 6.1 Stack Allocation

**Total FreeRTOS Heap:** 17 KB (17,408 bytes)

**Current Allocation:**

| Task | Stack Size | Priority | Status |
|------|------------|----------|--------|
| Startup | 500 bytes | 5 | Suspended after init |
| Heartbeat | 128 bytes | 1 | Running |
| Idle | 150 bytes | 0 | Auto-created |
| **Total** | **778 bytes** | - | **~4.5% of heap** |

**Remaining Heap:** ~16.6 KB for future tasks and queues

---

### 6.2 Stack Overflow Detection

**FreeRTOS Configuration:**

```c
#define configCHECK_FOR_STACK_OVERFLOW  2  // Method 2 (most thorough)
```

**Overflow Hook:**

```c
void vApplicationStackOverflowHook(TaskHandle_t xTask, char *pcTaskName)
{
    sys_log_print_log("FATAL: Stack overflow in task: %s", pcTaskName);

    // Halt system (debug mode)
    while (1);

    // Future: Log error and reset system
}
```

**How it works:**
- Method 2 fills stack with known pattern (0xA5)
- Checks if pattern is overwritten on context switch
- If overwritten, calls hook function

---

### 6.3 Stack Usage Monitoring

**Get stack high water mark (minimum free stack):**

```c
UBaseType_t free_stack = uxTaskGetStackHighWaterMark(task_handle);
sys_log_print_log("Task '%s' free stack: %d bytes", task_name, free_stack * 4);
// Multiply by 4 for STM32 (32-bit words)
```

**Recommendations:**
- Monitor during development
- Increase stack size if high water mark < 10% of total

---

## 7. Task Timing Analysis

### 7.1 Worst-Case Execution Time (WCET)

| Task | WCET | Frequency | CPU Usage |
|------|------|-----------|-----------|
| Startup | 500 ms (one-shot) | Once | N/A |
| Heartbeat | < 10 μs | 2 Hz | < 0.002% |
| Idle | Variable | Continuous | Remainder |
| **Total** | - | - | **< 0.01%** |

**Current system is very lightly loaded.**

---

### 7.2 Response Time Analysis

**Scenario:** CAN command arrives, how long until response?

```
1. CAN RX interrupt fires: 0 μs
   ├─> ISR pushes to queue: +5 μs
   ├─> Context switch to Command Handler (P4): +20 μs
   └─> Total: 25 μs

2. Command Handler processes:
   ├─> Validate command: +50 μs
   ├─> Notify Image Capture Task: +10 μs
   ├─> Send ACK via CAN: +100 μs
   └─> Total: 160 μs

3. Response transmitted:
   └─> CAN TX: +250 μs (8-byte frame @ 500 kbps)

Total Response Time: ~435 μs (< 0.5 ms)
```

---

## 8. Debugging Tasks

### 8.1 Task List

**Get list of all tasks:**

```c
char task_list_buffer[512];
vTaskList(task_list_buffer);
sys_log_print_msg(task_list_buffer);
```

**Output Example:**

```
Name          State  Priority  Stack  Num
--------------------------------------------
Startup       X      5         392    1
Heartbeat     R      1         98     2
IDLE          R      0         110    3

State: R=Running, B=Blocked, S=Suspended, D=Deleted
Stack: Minimum free stack (words)
```

---

### 8.2 Run-Time Stats

**Enable in FreeRTOSConfig.h:**

```c
#define configGENERATE_RUN_TIME_STATS  1
#define configUSE_STATS_FORMATTING_FUNCTIONS  1
```

**Get runtime stats:**

```c
char stats_buffer[512];
vTaskGetRunTimeStats(stats_buffer);
sys_log_print_msg(stats_buffer);
```

**Output Example:**

```
Task            Abs Time      % Time
--------------------------------------
Idle            99950         99.95%
Heartbeat       10            0.01%
Startup         40            0.04%
```

---

## 9. Best Practices

### 9.1 Task Design

1. **One Responsibility per Task**
   - Each task should have a single, well-defined purpose

2. **Avoid Busy Waiting**
   - Use blocking calls (vTaskDelay, xQueueReceive, etc.)
   - Don't poll in tight loops

3. **Minimize Critical Sections**
   - Keep `taskENTER_CRITICAL()` / `taskEXIT_CRITICAL()` short

4. **Use Appropriate Priorities**
   - Critical real-time tasks: Priority 4-5
   - Normal tasks: Priority 2-3
   - Background tasks: Priority 1

---

### 9.2 Resource Sharing

1. **Always Use Mutexes for Shared Resources**
   - SPI buses, I2C buses, flash memory, etc.

2. **Acquire Mutexes in Same Order**
   - Prevents deadlock

3. **Use Timeout on Mutex Acquisition**
   - Don't wait forever (use `pdMS_TO_TICKS(timeout)`)

---

### 9.3 Memory Management

1. **Prefer Static Allocation**
   - Create tasks and queues at startup
   - Avoid dynamic allocation during runtime

2. **Monitor Heap Usage**
   - `xPortGetFreeHeapSize()` returns free heap bytes

3. **Size Stacks Appropriately**
   - Use `uxTaskGetStackHighWaterMark()` to verify

---

## 10. Adding a New Task

### Step-by-Step Guide

1. **Define Task Function**

```c
// In /firmware/tasks/my_task.c
void vTaskMyTask(void *pvParameters)
{
    // Initialization

    while (1) {
        // Task work

        // Block/delay
        vTaskDelay(pdMS_TO_TICKS(1000));
    }
}
```

2. **Declare in Header**

```c
// In /firmware/tasks/my_task.h
void vTaskMyTask(void *pvParameters);
```

3. **Create Task**

```c
// In /firmware/tasks/tasks.c
#include "tasks/my_task.h"

void create_tasks(void)
{
    // ... existing tasks ...

    xTaskCreate(vTaskMyTask, "MyTask", 256, NULL, 3, NULL);
}
```

4. **Assign Priority**
   - Choose based on timing requirements
   - Higher priority for real-time, lower for background

5. **Test and Monitor**
   - Check stack usage with `uxTaskGetStackHighWaterMark()`
   - Verify task is running with `vTaskList()`

---

## 11. Summary

### Current Tasks

| Task | Priority | Purpose | Status |
|------|----------|---------|--------|
| Startup | 5 | System initialization | Complete |
| Heartbeat | 1 | Visual health check | Complete |
| Idle | 0 | Background (automatic) | Complete |

### Planned Tasks

| Task | Priority | Purpose | Complexity |
|------|----------|---------|------------|
| Command Handler | 4 | Process CAN commands | Medium |
| Image Capture | 3 | Camera control and storage | High |
| Telemetry | 2 | Periodic status reporting | Low |
| Watchdog | 5 | System health monitoring | Low |

### Key Takeaways

1. **FreeRTOS provides deterministic real-time scheduling**
2. **Current system is lightly loaded (~0.01% CPU usage)**
3. **17 KB heap provides ample space for future tasks**
4. **Use appropriate synchronization primitives to avoid race conditions**
5. **Always monitor stack usage during development**

---

**Document Version:** 1.0
**Last Updated:** 2025-11-18
**Author:** SLCam Development Team
