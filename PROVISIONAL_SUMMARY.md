# Betaflight Project - High-Level Summary

**Generated**: 2025-12-15
**Base Version**: v4.5.3
**Repository**: https://github.com/betaflight/betaflight

## What is Betaflight?

High-performance flight controller firmware for drones (multi-rotor craft) and fixed-wing aircraft. Designed for ARM Cortex microcontrollers with emphasis on flight performance, stability, and wide hardware support.

## Key Statistics

- **~118,500 lines** of C code
- **6 MCU families** supported (STM32F4/F7/G4/H7, AT32F4, SITL simulator)
- **400+ source files** across major subsystems
- **30+ receiver protocols** (CRSF, FrSky, Spektrum, S.BUS, etc.)
- **Build system**: GNU Make with MCU-specific configurations
- **License**: GPL v3

## Core Architecture

Real-time scheduler (~32kHz) coordinates:

```
RC Input → Sensor Fusion (IMU) → PID Control → Motor Mixing → ESC Output
          ↓                        ↓              ↓
      Telemetry                 OSD         Blackbox Logging
```

## Major Subsystems

### Flight Control Core (`src/main/fc/`, `src/main/flight/`)
- Initialization & task management
- RC input processing & flight modes
- **PID controller** (53KB - stabilization heart)
- **IMU processing** (sensor fusion)
- **Motor mixer** (control → motor outputs)
- Failsafe & GPS rescue

### Hardware Abstraction (`src/main/drivers/` - 162 subdirs)
- 38 gyro/accelerometer drivers
- 23 barometer, 21 compass drivers
- STM32/AT32 peripheral drivers (SPI, I2C, UART, timers, DMA, USB)
- DShot motor protocol
- Bus abstractions

### Sensors (`src/main/sensors/`)
- Gyro, accelerometer, battery monitoring
- Barometer, compass, rangefinder
- ESC telemetry

### Communications
- **RX** (`src/main/rx/`): 30+ receiver protocols
- **Telemetry** (`src/main/telemetry/`): CRSF, FrSky, HoTT, MAVLink, etc.
- **MSP** (`src/main/msp/`): Configurator protocol
- **CLI** (`src/main/cli/`): Command-line interface

### I/O Subsystems (`src/main/io/`)
- Serial, GPS, LED strips, VTX control
- USB (CDC, MSC), flash filesystem
- OSD (`src/main/osd/`): Video overlay
- Blackbox (`src/main/blackbox/`): Flight data logging

### Configuration (`src/main/config/`, `src/main/pg/`)
- Modular parameter groups
- EEPROM storage
- CMS menu system (`src/main/cms/`)

## Supported Hardware

| MCU Family | Core | Speed | RAM | Flash | Use Case |
|------------|------|-------|-----|-------|----------|
| STM32F4 | Cortex-M4 | 168MHz | 192KB | 512KB-1MB | Entry-level |
| STM32F7 | Cortex-M7 | 216MHz | 256-512KB | 512KB-2MB | Mid-range |
| STM32G4 | Cortex-M4 | 170MHz | 128KB | 256KB | Modern budget |
| STM32H7 | Cortex-M7 | 480MHz | 512KB-1MB | 1-2MB | High-performance |
| AT32F4 | Cortex-M4 | 240MHz | 448KB | 2-4MB | STM32 alternative |

## Build System

- **Main**: `Makefile` (22KB)
- **MCU configs**: `mk/mcu/*.mk`
- **Features**: LTO optimization, debug symbols, external bootloader support
- **CI/CD**: GitHub Actions workflows

## External Dependencies (`lib/main/`)

- CMSIS (ARM standard interfaces)
- STM32Fx/AT32F43x vendor HAL libraries
- USB device/OTG libraries
- MAVLink, BoschSensortec sensor libraries

## Key Architectural Patterns

1. **Modular target system** - Board-specific configs in `src/main/target/`
2. **Parameter groups** - Configuration organized in logical modules
3. **Feature flags** - Compile-time optimization
4. **Protocol abstraction** - Common interfaces for RX/telemetry
5. **HAL abstraction** - MCU-independent peripheral drivers
6. **Scheduler-based design** - Deterministic non-blocking tasks
7. **CLI debugging** - Runtime parameter inspection

---

*For full detailed analysis, see the complete exploration results from agent a1a8844*
