# LoRa Communication with SX1262 and STM32F070RB

> Basic LoRa Transmit/Receive implementation using the Semtech SX1262 transceiver and the STM32 Nucleo-F070RB development board.

---

## Table of Contents

- [Overview](#overview)
- [Hardware Requirements](#hardware-requirements)
- [Pin Configuration & Wiring](#pin-configuration--wiring)
  - [SPI2 Interface](#spi2-interface)
  - [Radio Control Pins](#radio-control-pins)
  - [Wiring Table](#wiring-table)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
  - [1. Clone the Repository](#1-clone-the-repository)
  - [2. Wire the Hardware](#2-wire-the-hardware)
  - [3. Build and Flash](#3-build-and-flash)
  - [4. Open a Serial Monitor](#4-open-a-serial-monitor)
- [Board Configuration Header](#board-configuration-header)
- [Serial Debug Output](#serial-debug-output)
- [Core API Reference](#core-api-reference)
  - [LoRa_Init()](#lora_init)
  - [LoRa_Send()](#lora_send)
  - [LoRa_Receive()](#lora_receive)
- [Expected Console Output](#expected-console-output)
- [Resources](#resources)

---

## Overview

This project demonstrates a minimal LoRa communication link using:

- **MCU:** STM32F070RB (Nucleo-F070RB evaluation board)
- **Radio:** Semtech SX1262 LoRa transceiver
- **Interface:** SPI2 peripheral
- **Debug output:** UART2 → USB virtual COM port (via ST-LINK)

The implementation covers the full SX1262 initialization sequence as described in the official Semtech datasheet, along with a polling-based transmit function and an interrupt-driven receive function using the DIO1 line.

---

## Hardware Requirements

| Component | Description |
|---|---|
| STM32 Nucleo-F070RB | STM32F070RB development board with ST-LINK/V2 |
| SX1262 Module | LoRa transceiver breakout (e.g., Ra-01SH or equivalent) |
| Jumper Wires | Male-to-female for breadboard connections |
| USB Cable | Micro-USB for programming and serial output |

> **Note:** Two identical setups are required to test the full TX/RX link — one flashed as transmitter and one as receiver (or both in loopback with role switching).

---

## Pin Configuration & Wiring

All pin assignments are defined in `Nucleo-F070RB-board-config.h`. Modify this file to adapt the project to a different board or pinout.

### Radio Control Pins

| Signal | STM32 Pin | Port | Description |
|---|---|---|---|
| `RADIO_NSS` | `PA12` | `GPIOA` | SPI Chip Select (active low) |
| `RADIO_RESET` | `PA8` | `GPIOA` | Radio hardware reset (active low) |
| `RADIO_BUSY` | `PB9` | `GPIOB` | Busy indicator — wait until LOW before sending commands |
| `RADIO_DIO1` | `PB8` | `GPIOB` | Interrupt line — signals TX done, RX done, timeout |

### SPI2 Interface

| Signal | STM32 Pin | Port | Description |
|---|---|---|---|
| `SPI2_SCK` | `PB10` | `GPIOB` | SPI Clock |
| `SPI2_MOSI` | `PC3` | `GPIOC` | Master Out / Slave In |
| `SPI2_MISO` | `PC2` | `GPIOC` | Master In / Slave Out |

### Wiring Table

| SX1262 Pin | STM32 Nucleo Pin | Signal |
|---|---|---|
| NSS / CS | PA12 | Chip Select |
| RESET | PA8 | Reset |
| BUSY | PB9 | Busy |
| DIO1 | PB8 | IRQ / Interrupt |
| SCK | PB10 | SPI2 Clock |
| MOSI | PC3 | SPI2 MOSI |
| MISO | PC2 | SPI2 MISO |
| VCC | 3.3V | Power |
| GND | GND | Ground |

> ⚠️ **Important:** The SX1262 operates at **3.3 V logic levels**. Do **not** connect it to 5 V pins. The Nucleo board's morpho/Arduino headers provide a 3.3 V supply rail suitable for powering the module directly.

---

## Project Structure

```
STM32F070RB_LoRa_sx1262_Tx_Rx/               # Repository root
│
├── LoRa_sx1262/                             # STM32CubeIDE project
│   ├── Core/
│   │   ├── Inc/
│   │   │   ├── Nucleo-F070RB-board-config.h  # Board-specific pin & SPI definitions
│   │   │   ├── gpio.h
│   │   │   ├── lr_fhss_mac.h
│   │   │   ├── lr_fhss_v1_base_types.h
│   │   │   ├── main.h
│   │   │   ├── spi.h
│   │   │   ├── stm32f0xx_hal_conf.h
│   │   │   ├── stm32f0xx_it.h
│   │   │   ├── sx126x.h                      # SX1262 core driver header
│   │   │   ├── sx126x_driver_version.h
│   │   │   ├── sx126x_hal.h                  # HAL abstraction layer header
│   │   │   ├── sx126x_lr_fhss.h
│   │   │   ├── sx126x_regs.h                 # SX1262 register definitions
│   │   │   └── usart.h
│   │   └── Src/
│   │       ├── gpio.c
│   │       ├── lr_fhss_mac.c
│   │       ├── main.c                        # Application entry point (TX/RX loop)
│   │       ├── spi.c
│   │       ├── stm32f0xx_hal_msp.c
│   │       ├── stm32f0xx_it.c
│   │       ├── sx126x.c                      # SX1262 core driver (Init, Send, Receive)
│   │       ├── sx126x_driver_version.c
│   │       ├── sx126x_hal.c                  # SPI/GPIO HAL bridge for SX1262
│   │       ├── sx126x_lr_fhss.c
│   │       ├── syscalls.c                    # printf → UART2 redirect (_write)
│   │       ├── sysmem.c
│   │       ├── system_stm32f0xx.c
│   │       └── usart.c
│   ├── Drivers/                             # STM32 HAL drivers (auto-generated)
│   └── ...                                  # CubeIDE project files (.ioc, Makefile, etc.)
│
├── DS_SX1261-2_V2_1.pdf                     # Semtech SX1262 datasheet
├── STM32 Arm.pdf                            # STM32 ARM reference
├── STM32F070RB-Pindiagram.png               # Nucleo-F070RB pin diagram
├── reference.pdf                            # Additional reference material
├── um1724-stm32-nucleo64-boards-...pdf      # Nucleo-64 user manual
├── um1785-description-of-stm32f0-hal-...pdf # STM32F0 HAL driver description
├── user manual.pdf                          # User manual
└── Setup                                    # Setup notes / wiring guide
```

---

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>
```

### 2. Wire the Hardware

Connect the SX1262 module to the Nucleo-F070RB board according to the [Wiring Table](#wiring-table) above. Double-check VCC and GND before powering the board.

### 3. Build and Flash

Open the project in **STM32CubeIDE** (or your preferred toolchain):

1. Import the project: `File → Import → Existing Projects into Workspace`
2. Build: `Project → Build All` (or `Ctrl+B`)
3. Flash: `Run → Debug` or use the **Run** button to flash and execute

Alternatively, use the STM32CubeProgrammer to flash a pre-built `.bin` or `.hex` file.

### 4. Open a Serial Monitor

The firmware redirects `printf()` output to **UART2**, which is connected to the ST-LINK virtual COM port. Open your preferred serial terminal and connect to the board's COM port.

| Setting | Value |
|---|---|
| Baud Rate | `115200` |
| Data Bits | `8` |
| Parity | `None` |
| Stop Bits | `1` |
| Flow Control | `None` |

**Recommended serial terminal applications:**

- [Termite](https://www.compuphase.com/software_termite.htm) (Windows)
- [PuTTY](https://www.putty.org/) (Windows / Linux)
- [CoolTerm](https://freeware.the-meiers.org/) (macOS / Windows / Linux)
- STM32CubeIDE built-in console

---

## Board Configuration Header

All hardware-specific definitions are centralized in `Nucleo-F070RB-board-config.h`. This makes it straightforward to port the project to a different STM32 board by updating pin assignments in one place.

```c
/*!
 * @name Radio Control Pins
 * @{
 */
#define RADIO_NSS_PIN                   GPIO_PIN_12
#define RADIO_NSS_PORT                  GPIOA
#define RADIO_RESET_PIN                 GPIO_PIN_8
#define RADIO_RESET_PORT                GPIOA
#define RADIO_BUSY_PIN                  GPIO_PIN_9
#define RADIO_BUSY_PORT                 GPIOB
#define RADIO_DIO1_PIN                  GPIO_PIN_8
#define RADIO_DIO1_PORT                 GPIOB
/** @} */

/*!
 * @name SPI Configuration
 * @{
 */
#define RADIO_SPI                       SPI2
#define RADIO_SPI_CLK_PIN               GPIO_PIN_10
#define RADIO_SPI_CLK_PORT              GPIOB
#define RADIO_SPI_MOSI_PIN              GPIO_PIN_3
#define RADIO_SPI_MOSI_PORT             GPIOC
#define RADIO_SPI_MISO_PIN              GPIO_PIN_2
#define RADIO_SPI_MISO_PORT             GPIOC
/** @} */
```

---

## Serial Debug Output

`printf()` statements are redirected to UART2 by overriding the standard `_write()` syscall:

```c
/* Redirect printf() to UART2 for debug output */
int _write(int file, char *ptr, int len) {
    HAL_UART_Transmit(&huart2, (uint8_t *)ptr, len, HAL_MAX_DELAY);
    return len;
}
```

This approach requires no additional middleware — all `printf()` calls in the application will appear on the serial terminal automatically after the HAL UART2 peripheral is initialized.

---

## Core API Reference

### `LoRa_Init()`

**Purpose:** Initializes the SX1262 and configures it for LoRa operation.

This function follows the initialization sequence prescribed in the SX1262 datasheet:

1. Hardware reset of the SX1262 via `RADIO_RESET`
2. Wait for the `RADIO_BUSY` line to go LOW
3. Set the device into **Standby mode** (`SetStandby`)
4. Select the packet type as **LoRa** (`SetPacketType`)
5. Configure the RF frequency (`SetRfFrequency`)
6. Set the TX output power and ramp time (`SetTxParams`)
7. Configure the LoRa modulation parameters — spreading factor, bandwidth, coding rate (`SetModulationParams`)
8. Configure the LoRa packet parameters — preamble length, header type, payload length, CRC, IQ inversion (`SetPacketParams`)
9. Configure and enable the DIO1 interrupt mask (`SetDioIrqParams`)
10. Calibrate the image rejection for the selected frequency band (`CalibrateImage`)

```c
void LoRa_Init(void);
```

> All LoRa parameters (frequency, spreading factor, bandwidth, etc.) are defined as macros within `sx1262.h` or `sx1262.c`. Refer to that file to adjust the radio configuration.

---

### `LoRa_Send()`

**Purpose:** Transmits a hardcoded payload over the LoRa link.

Execution flow:

1. Write the payload into the SX1262 data buffer (`WriteBuffer`)
2. Issue the `SetTx` command to start transmission
3. Poll `RADIO_BUSY` or wait for the `TxDone` IRQ on DIO1
4. Clear the IRQ status register

```c
void LoRa_Send(void);
```

> The transmitted payload is hardcoded in the source. To send dynamic data, modify the buffer write step to pass in a user-supplied array and length.

---

### `LoRa_Receive()`

**Purpose:** Puts the SX1262 into continuous receive mode and waits for an incoming LoRa packet.

Execution flow:

1. Issue the `SetRx` command with a timeout value (or `0xFFFFFF` for continuous mode)
2. Wait for the `RxDone` IRQ on DIO1
3. Read the received payload length and buffer offset from the status registers (`GetRxBufferStatus`)
4. Read the payload from the SX1262 buffer (`ReadBuffer`)
5. Print the received data and RSSI/SNR via the serial console
6. Clear the IRQ status register

```c
void LoRa_Receive(void);
```

> For the receive function to work, the remote transmitter **must** be configured with identical LoRa parameters (frequency, spreading factor, bandwidth, coding rate, and sync word).

---

## Expected Console Output

After a successful flash and boot, the serial terminal (e.g. Termite at **COM6, 115200 bps, 8N1**) will display the initialization sequence followed by an interactive prompt:

**Initialization output:**
```
[INFO] lora init!
[INFO] lora RESET!
[INFO] lora WAKEUP!
[INFO] lora STAND-BY!
[INFO] Setting sx1262 in LoRa mode!......
[INFO] Setting RF frequency: 868000000 Hz
[DEBUG] Converted frequency in PLL steps: 0x36400000 (910163968 steps)
[INFO] RF frequency set successfully.
[INFO] Setting frequency........!
[INFO] RF frequency set successfully.
[INFO] Setting LoRa Params....!
[INFO] Setting LoRa modulation parameters:
[INFO] Spreading Factor: SF7
[INFO] Bandwidth: 125 kHz
[INFO] Coding Rate: 4/8
[INFO] LDRO: Disabled
```

**Transmit (`tx`) output:**
```
Enter "tx" to send data and enter "rx" to receive data: tx
[DEBUG] Received command: tx
[INFO] Sending data via LoRa...
[INFO] Initialized LoRa TX Function..........
[INFO] Sending DATA..........
[INFO] Send DATA size of '17': Hello 0123456789
[DEBUG] IRQ State = 1
[INFO] Tx is Successful!
```

**Receive (`rx`) output:**
```
Enter "tx" to send data and enter "rx" to receive data: rx
[DEBUG] Received command: rx
[INFO] Receiving data via LoRa...
[INFO] Lora RX Function initialised.....
Here:
RX Timeout, restarting...
[INFO] Lora RX Function initialised.....
Here:
[DEBUG] IRQ State = 2
Received (5 bytes): hello
```

**Invalid command output:**
```
[ERROR] Invalid command! Please enter "tx" or "rx".
```

> The firmware accepts interactive commands over UART. Type `tx` to transmit the hardcoded payload or `rx` to enter receive mode and listen for an incoming packet. If no packet arrives within the timeout window, the RX function automatically restarts.



> Actual values will vary based on your LoRa configuration, antenna quality, and distance between nodes.

---

## Resources

- [Semtech SX1262 Datasheet](https://www.semtech.com/products/wireless-rf/lora-connect/sx1262) — Official datasheet covering the complete command set and initialization procedure
- [STM32F070RB Reference Manual (RM0360)](https://www.st.com/resource/en/reference_manual/rm0360-stm32f030x4x6x8xc-and-stm32f070x6xb-advanced-armbased-32bit-mcus-stmicroelectronics.pdf) — STM32F070 peripheral documentation
- [Nucleo-F070RB User Manual (UM1724)](https://www.st.com/resource/en/user_manual/um1724-stm32-nucleo64-boards-mb1136-stmicroelectronics.pdf) — Board-level hardware reference
- [STM32CubeIDE](https://www.st.com/en/development-tools/stm32cubeide.html) — Recommended IDE for building and flashing
- [LoRa Alliance — LoRaWAN Specification](https://lora-alliance.org/resource_hub/lorawan-specification-v1-0-3/) — Higher-level network layer reference (optional)
