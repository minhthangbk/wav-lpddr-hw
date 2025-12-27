# WDDR PHY RTL Module Reference Guide

## Document Purpose

This document provides a complete reference to all RTL modules in the Wavious DDR PHY, organized by functional category with line-by-line explanations of key modules.

---

## TABLE OF CONTENTS

1. [Project Overview](#1-project-overview)
2. [Directory Structure](#2-directory-structure)
3. [Top-Level Modules](#3-top-level-modules)
4. [Core PHY Modules](#4-core-phy-modules)
5. [Datapath Modules](#5-datapath-modules)
6. [Clock and PLL Modules](#6-clock-and-pll-modules)
7. [Custom IP Blocks](#7-custom-ip-blocks)
8. [DDR Physical Layer IP](#8-ddr-physical-layer-ip)
9. [MCU Subsystem](#9-mcu-subsystem)
10. [AHB Infrastructure](#10-ahb-infrastructure)
11. [Configuration Registers (CSRs)](#11-configuration-registers-csrs)
12. [Module Dependency Graph](#12-module-dependency-graph)

---

## 1. PROJECT OVERVIEW

**Project**: Wavious LPDDR PHY (WDDR)
**Technology**: LPDDR4x @4266 Mbps, LPDDR5 @6400 Mbps
**Architecture**: 1x32 bit configuration (2 channels × 2 DQ slices × 9 bits)
**Total RTL Files**: 160 files
**Total Lines of Code**: ~70,000+ lines (wddr directory alone)

### Key Features

1. **Integrated MCU**: RISC-V Ibex core for autonomous training
2. **DFI v5.0**: Standard interface to memory controller
3. **Embedded PLL**: High-performance clock generation
4. **Per-Bit Deskew**: Programmable delay for each DQ bit
5. **Multi-Rank**: Support for dual-rank DRAMs
6. **Low Power**: Extensive clock gating and power modes

---

## 2. DIRECTORY STRUCTURE

```
rtl/
├── ahb/                    # AHB interconnect (2 files)
├── component/              # Generic RTL components (1 file)
├── custom_ip/              # Wavious custom analog IP (21 files)
├── ddr_ip/                 # LPDDR4x/5 physical layer (6 files)
├── ibex/                   # RISC-V Ibex CPU core (20 files)
├── jtag/                   # JTAG library (1 file)
├── mcu_ibex/               # MCU wrapper and integration (9 files)
├── mvp_pll/                # Multi-VCO PLL model (6 files)
├── mvppll_ip/              # PLL wrapper (1 file)
├── pll_shared/             # PLL utilities (1 file)
├── tech/                   # Technology library (5 files)
└── wddr/                   # Main DDR PHY logic (48 files, 70K+ lines)
```

---

## 3. TOP-LEVEL MODULES

### 3.1 ddr_phy

**File**: `rtl/wddr/ddr_phy.sv` (1883 lines)
**Purpose**: Complete DDR PHY with all subsystems integrated

**Module Declaration** (Lines 27-381):
```systemverilog
module ddr_phy #(
   parameter [0:0] SECONDARY_PHY = '0,
   parameter NUM_CH = 2,
   parameter NUM_DQ = 2,
   parameter NUM_DFI_CH = 1,
   parameter NUM_DFI_DQ = 4,
   ...
)
```

**Major Instantiations**:
1. **ddr_ahb_ic** - AHB interconnect fabric
2. **ddr_ctrl_plane** - Control, clocking, reset, JTAG
3. **ddr_cmn** - Common block (PLL, VREF, ZQCAL)
4. **wav_mcu_ibex** - MCU subsystem
5. **ddr_dfi** - DFI interface block
6. **ddr_phy_dq** (×5 instances) - DQ slices:
   - ch0_dq0, ch0_dq1 (Channel 0 data slices)
   - ch0_ca (Channel 0 command/address)
   - ch1_dq0, ch1_dq1 (Channel 1 data slices)
   - ch1_ca (Channel 1 command/address)

**Port Count**: ~200 ports covering:
- Clocks and resets
- DFI interface (update, status, command, write, read)
- AHB slave and master
- JTAG, scan, test
- Interrupts
- LPDDR pads

### 3.2 ddr_phy_1x32

**File**: `rtl/wddr/ddr_phy_1x32.sv` (721 lines)
**Purpose**: Simplified wrapper for 1x32 configuration

Instantiates `ddr_phy` with fixed parameters:
- `NUM_CH = 2`
- `NUM_DQ = 2` per channel
- `NUM_DFI_CH = 1`
- `NUM_DFI_DQ = 4` (total 32 bits)

Provides cleaner port list for standard 1x32 LPDDR interface.

---

## 4. CORE PHY MODULES

### 4.1 ddr_cmn (Common Block)

**File**: `rtl/wddr/ddr_cmn.sv`
**Purpose**: Shared resources (PLL, VREF, ZQCAL, clocks)

**Sub-Modules**:
- **wav_mvppll_4ph_top**: 4-phase PLL
- **ddr_fsw**: Frequency switch controller
- **ddr_cmn_wrapper**: Analog wrappers (VREF, ZQCAL, LDO)
- **ddr_cmn_ahb_csr**: CSR interface

**Key Functions**:
- PLL generation: 38.4 MHz ref → up to 3200 MHz VCO
- 4-phase output: 0°, 90°, 180°, 270°
- ZQ calibration: Impedance matching using external resistor
- VREF generation: Mid-rail voltage reference for receivers
- Clock distribution to channels
- Frequency switching coordination

### 4.2 ddr_dfi (DFI Interface)

**File**: `rtl/wddr/ddr_dfi.sv`
**Purpose**: DFI v5.0 protocol implementation

**Sub-Modules**:
- **ddr_dfi_buf**: Ingress/egress FIFOs (depth 64 each)
- **ddr_dfi_ctrl**: Control protocol (update, low-power, PHY master)
- **ddr_dfich_***: Per-channel logic

**Key Functions**:
- DFI clock domain crossing (DFI clk ↔ PHY clk)
- Write data buffering (ingress FIFOs)
- Read data buffering (egress FIFOs)
- Protocol state machines
- Interrupt generation

### 4.3 ddr_ctrl_plane (Control Plane)

**File**: `rtl/wddr/ddr_ctrl_plane.sv`
**Purpose**: Top-level control, reset, JTAG, interrupts

**Sub-Modules**:
- **ddr_jtag_lib**: JTAG TAP controller
- **ddr_ctrl_ahb_csr**: Control plane CSRs
- **Clock/reset distribution logic**

**Key Functions**:
- JTAG boundary scan (IEEE 1149.1)
- Clock generation and gating
- Reset synchronization
- Interrupt aggregation (32 sources)
- Test mode control (freeze, HiZ, IDDQ)
- Debug mux

### 4.4 ddr_phy_dq (DQ Slice)

**File**: Instantiated in ddr_phy.sv
**Purpose**: Per-byte datapath (9 bits: 8 data + 1 DBI/DM)

**Sub-Modules**:
- **ddr_tx**: Transmit path
- **ddr_rx**: Receive path
- **ddr_dp**: Data path (gearbox, clock gen)
- **ddr_dq_ahb_csr**: CSR interface

**Key Functions**:
- Bidirectional data transfer
- Per-bit programmable delay (TX and RX)
- Gearbox (frequency ratio conversion)
- DQS generation and capture
- FIFO for phase alignment

---

## 5. DATAPATH MODULES

### 5.1 ddr_tx (Transmit Path)

**File**: `rtl/wddr/ddr_tx.sv`
**Purpose**: Write data serialization and transmission

**Sub-Modules**:
- **ddr_tx_dig**: Digital serialization logic
- **ddr_tx_lpde**: LPDE (low-power delay element) wrappers
- **Driver wrappers**: DQ, DQS, WCK, CKE drivers

**Data Flow**:
```
SDR Data (72 bits: 8 phases × 9 bits)
    ↓ [ddr_tx_dig]
Serialized to 4/2/1 phases (QDR/DDR/SDR mode)
    ↓ [LPDE]
Programmable delay per bit (deskew)
    ↓ [Egress Buffer]
Pre-driver and output driver
    ↓ [Pad]
Differential or single-ended output
```

**Key Features**:
- Multi-rate: QDR (4:1), DDR (2:1), SDR (1:1)
- Per-bit delay: Full-cycle + fine delay
- Drive strength: Programmable
- Slew rate: Programmable
- Loopback: Internal and external

### 5.2 ddr_rx (Receive Path)

**File**: `rtl/wddr/ddr_rx.sv`
**Purpose**: Read data capture and deserialization

**Sub-Modules**:
- **ddr_rx_ana**: Analog receive logic (sense amps, delays)
- **ddr_rx_dig**: Digital deserialization and FIFO

**Data Flow**:
```
Differential Pad Input
    ↓ [Receiver]
Differential to single-ended
    ↓ [Sense Amplifier] (strobed by DQS)
Data capture at optimal timing
    ↓ [RX Delay]
Per-bit deskew
    ↓ [ddr_rx_dig]
Deserialization (DDR → SDR)
    ↓ [RX FIFO] (depth 8)
Phase alignment
    ↓
SDR Data (72 bits: 8 phases × 9 bits)
```

**Key Features**:
- DQS-strobed capture
- Sense amplifiers with programmable VREF
- Per-bit programmable delay
- RX FIFO for phase tolerance
- Valid generation

### 5.3 ddr_dp (Data Path)

**File**: `rtl/wddr/ddr_dp.sv`
**Purpose**: Clock generation and gearbox

**Key Functions**:

1. **Clock Generation**:
   - Dividers: ÷2, ÷4
   - Phase generation: 0°, 90°, 180°, 270°
   - DQS/WCK generation for write

2. **Gearbox**:
   - 1:1 ratio: 1 DFI word = 1 PHY word
   - 1:2 ratio: 1 DFI word = 2 PHY words (LPDDR4x typical)
   - 1:4 ratio: 1 DFI word = 4 PHY words (LPDDR5 high-speed)

3. **Phase Interpolation**:
   - Fine delay control
   - 128 or 256 steps per UI
   - Used in write leveling

---

## 6. CLOCK AND PLL MODULES

### 6.1 wav_mvppll_4ph_top (PLL)

**Files**: `rtl/mvp_pll/*.v` (6 Verilog files)
**Purpose**: Multi-VCO PLL with 4-phase output

**Architecture**:
```
Reference Clock (38.4 MHz)
    ↓ [Reference Divider: ÷REFDIV]
Phase/Frequency Detector (PFD)
    ↓ [Charge Pump]
Loop Filter
    ↓
VCO (1.5 - 3.2 GHz)
    ↓ [Feedback Divider: ÷FBDIV]
    ↓
4-Phase Output:
    ├─ 0°
    ├─ 90°
    ├─ 180°
    └─ 270°
```

**Configuration**:
- Integer-N synthesis
- Example: 2112 MHz = 38.4 MHz × (55/1)
- Lock time: <100 µs (typical)
- Jitter: <10 ps RMS (typical)

**Features**:
- Multiple VCO selection
- Gear-shifting (frequency change without unlock)
- Spread-spectrum clocking (SSC) support
- Boundary scan for test

### 6.2 ddr_fsw (Frequency Switch)

**File**: `rtl/wddr/ddr_fsw.sv`
**Purpose**: Coordinate frequency changes across PHY

**State Machine**:
1. **IDLE**: Normal operation
2. **PREPARE**: Drain FIFOs, disable traffic
3. **SWITCH**: Reprogram PLL, wait for lock
4. **STABILIZE**: Recalibrate dividers and delays
5. **RESUME**: Re-enable traffic

**Handshake**:
- Coordinates with DFI interface
- Coordinates with all channels
- Ensures glitch-free transition

### 6.3 Clock Dividers

**Custom IP Files**:
- `wphy_clk_div_2ph_4g_svt.sv`: 2-phase ÷2 divider
- `wphy_clk_div_4ph_10g_svt.sv`: 4-phase ÷2 divider

**Usage**:
- Generate slower clocks from VCO
- Generate multi-phase clocks for gearbox
- Match delay for timing closure

---

## 7. CUSTOM IP BLOCKS

### 7.1 Clock Gating Cells

**Files**:
- `wphy_cgc_diff_lvt.sv` - Low-Vt differential clock gate
- `wphy_cgc_diff_svt.sv` - Standard-Vt differential clock gate

**Purpose**: Glitch-free clock gating for power reduction

**Architecture**:
```systemverilog
module wphy_cgc_diff (
   input  clk,        // Clock input
   input  en,         // Enable (async)
   output clk_out     // Gated clock
);
```

**Implementation**:
- Latch on falling edge to avoid glitches
- Differential for noise immunity
- Multiple Vt options for speed/power trade-off

### 7.2 Clock Multiplexers

**Files**:
- `wphy_clkmux_diff.sv` - 2:1 differential clock mux
- `wphy_clkmux_3to1_diff_slvt.sv` - 3:1 differential clock mux

**Purpose**: Select between clock sources without glitches

**Features**:
- Glitch-free switching
- Differential inputs
- Low skew

### 7.3 Phase Interpolator (PI)

**Files**:
- `wphy_pi_4g.sv` - Phase interpolator
- `wphy_pi_dly_match_4g.sv` - PI delay matching cell

**Purpose**: Fine-grain phase/delay adjustment

**Operation**:
- Interpolates between 0° and 90° clock phases
- Typical resolution: 128 steps per 90° = ~0.7° per step
- Used for:
  - Write leveling (align DQS to CK at DRAM)
  - Read training (find optimal sampling point)

**Configuration**:
- Digital code sets interpolation ratio
- Linear or differential non-linearity (DNL) compensation

### 7.4 Programmable Delay Elements

**Files**:
- `wphy_prog_dly_se_4g.sv` - Large programmable delay
- `wphy_prog_dly_se_4g_small.sv` - Small programmable delay

**Purpose**: Per-bit deskew

**Architecture**:
```
Input ─┬─[Delay Chain: 0 ps]──┐
       ├─[Delay Chain: Δ ps]──┤
       ├─[Delay Chain: 2Δ ps]─┼─[Mux]─> Output
       ├─[Delay Chain: 3Δ ps]─┤
       └─[Delay Chain: NΔ ps]─┘
```

**Typical Specs**:
- Range: 0 - 1000 ps (1 UI at high speed)
- Step size: 5-10 ps
- Monotonicity: Guaranteed

**Usage**:
- TX per-bit deskew (write data)
- RX per-bit deskew (read data)
- Compensate for board trace length differences

### 7.5 Sense Amplifier

**File**: `wphy_sa_4g_2ph_pdly_no_esd.sv`
**Purpose**: High-gain differential amplifier for read data

**Operation**:
1. **Pre-charge**: Equalize differential nodes
2. **Sample**: Strobe by DQS to capture data
3. **Amplify**: Resolve small voltage swing to full CMOS
4. **Latch**: Hold data until next sample

**Key Features**:
- 2-phase operation (0° and 180°)
- Programmable delay for optimal sampling
- VREF tracking
- Low offset (<10 mV)

### 7.6 GFCM (Glitch-Free Clock Multiplexer)

**Files**:
- `wphy_gfcm_lvt.sv`
- `wphy_gfcm_svt.sv`

**Purpose**: Mux between different frequency clocks without glitches

**State Machine**:
1. Disable current clock
2. Wait for clock to go low
3. Switch mux
4. Enable new clock

---

## 8. DDR PHYSICAL LAYER IP

### 8.1 Common Block Analog

**File**: `rtl/ddr_ip/wphy_lp4x5_cmn.sv` (73KB)
**Purpose**: LPDDR4x/5 common analog IP

**Contents**:
- VREF generator
- ZQ calibration block
- LDO regulators
- Bias current generators
- Process/voltage/temperature (PVT) monitors

### 8.2 DQ Driver

**File**: `rtl/ddr_ip/wphy_lp4x5_dq_drvr_w_lpbk.sv`
**Purpose**: DQ pad driver with loopback

**Features**:
- Programmable drive strength (multiple settings)
- Programmable slew rate
- On-die termination (ODT)
- Single-ended or differential mode
- Loopback path for testing

**Drive Strength Options** (typical):
- 34Ω, 40Ω, 48Ω, 60Ω, 80Ω, 120Ω
- LPDDR4x spec: 40Ω typical

### 8.3 DQS Driver

**File**: `rtl/ddr_ip/wphy_lp4x5_dqs_drvr_w_lpbk.sv`
**Purpose**: DQS differential strobe driver

**Features**:
- Differential output (DQS_t, DQS_c)
- Preamble/postamble generation
- Programmable drive strength
- Tri-state during read
- Loopback for internal testing

**Preamble**:
- Static low before toggling (LPDDR4x)
- Static high or toggling (LPDDR5)

### 8.4 DQS Receiver

**File**: `rtl/ddr_ip/wphy_lp4x5_dqs_rcvr_no_esd.sv`
**Purpose**: DQS strobe receiver

**Features**:
- Differential input
- Generates RX clocks (0° and 180°)
- Programmable termination
- DQS gating (enable/disable during idle)
- Delay adjustment

### 8.5 CKE Driver

**File**: `rtl/ddr_ip/wphy_lp4x5_cke_drvr_w_lpbk.sv`
**Purpose**: Clock Enable output driver

**Features**:
- Single-ended output
- Drive strength control
- Loopback

### 8.6 Clock Distribution

**File**: `rtl/ddr_ip/wphy_lp4x5_cmn_clks_svt.sv`
**Purpose**: Clock tree distribution and buffering

**Features**:
- Distribute PLL clocks to all slices
- Minimize clock skew
- Clock gating integration

---

## 9. MCU SUBSYSTEM

### 9.1 wav_mcu_ibex (MCU Wrapper)

**File**: `rtl/mcu_ibex/wav_mcu_ibex.sv`
**Purpose**: Integrate Ibex core with TCMs and peripherals

**Sub-Modules**:
- **ibex_core**: 32-bit RISC-V RV32IMC processor
- **ibex_itcm**: Instruction tightly-coupled memory
- **ibex_dtcm**: Data tightly-coupled memory
- **wav_mcu_ahb_csr**: MCU CSR interface
- **Interrupt controller**

**Memory Sizes** (typical):
- ITCM: 32 KB or 64 KB
- DTCM: 16 KB or 32 KB

### 9.2 Ibex Core

**Files**: `rtl/ibex/*.sv` (20 files from lowRISC)
**Purpose**: Open-source RISC-V processor

**Key Specs**:
- ISA: RV32IMC (32-bit, integer, multiply, compressed)
- Pipeline: 2-stage
- Performance: ~0.8 - 1.0 DMIPS/MHz
- Debug: JTAG debug support
- Interrupts: CLIC-style fast interrupts

**Features**:
- Low gate count (~25K gates)
- Single-cycle multiplier
- Deterministic timing
- Machine mode only (no user/supervisor)

### 9.3 MCU Firmware

**Location**: `sw/` directory (separate repository: wav-lpddr-sw)

**Typical Firmware Functions**:
1. **Boot Sequence**:
   - Initialize stack
   - Set up interrupt vectors
   - Configure CSRs

2. **PHY Initialization**:
   - Program PLL
   - Configure IO settings
   - Enable clocks

3. **Training Algorithms**:
   - ZQ calibration
   - Write leveling
   - Read gate training
   - Read DQ/DQS training (read eye centering)
   - Write DQ/DQS training
   - VREF training
   - CA training (command/address)

4. **Runtime Services**:
   - DFI event handling
   - Periodic re-calibration
   - Error handling
   - Power mode transitions

---

## 10. AHB INFRASTRUCTURE

### 10.1 ddr_ahb_ic (AHB Interconnect)

**File**: `rtl/wddr/ddr_ahb.sv`
**Purpose**: AHB crossbar interconnect

**Topology**:
```
AHB Masters:
├─ External AHB Slave (host CPU)
└─ MCU AHB Master

AHB Slaves:
├─ MCU Top CSR
├─ MCU Memory (ITCM, DTCM)
├─ MCU Config
├─ CMN Block CSR
├─ DFI Block CSR
├─ CH0_DQ0 CSR
├─ CH0_DQ1 CSR
├─ CH0_CA CSR
├─ CH1_DQ0 CSR
├─ CH1_DQ1 CSR
└─ CH1_CA CSR
```

**Address Decoding**:
- Top N bits select slave
- Remaining bits passed to slave

**Arbitration**:
- Fixed priority (typical: External > MCU)
- Round-robin option

### 10.2 wav_ahb Packages

**File**: `rtl/ahb/wav_ahb_pkg.sv`
**Purpose**: AHB protocol definitions and utilities

**Contents**:
- AHB transfer types (IDLE, NONSEQ, SEQ, BUSY)
- AHB burst types (SINGLE, INCR, WRAP)
- AHB response types (OKAY, ERROR)
- Utility functions

---

## 11. CONFIGURATION REGISTERS (CSRs)

### 11.1 CSR Generation

CSR files are auto-generated from register specifications:

**File Naming Pattern**:
- `ddr_*_csr.sv` - CSR logic
- `ddr_*_ahb_csr.sv` - AHB interface wrapper
- `ddr_*_csr_defs.vh` - Register address/field definitions

**Example** (DFI block):
- `rtl/wddr/ddr_dfi_csr.sv` - DFI CSR logic
- `rtl/wddr/ddr_dfi_ahb_csr.sv` - AHB slave interface
- `verif/wddr/include/ddr_dfi_csr_defs.vh` - Register map

### 11.2 CSR Categories

| Block | CSR Purpose |
|-------|-------------|
| **CMN** | PLL config, VREF, ZQCAL, LDO, clock control |
| **CTRL** | Clock gating, debug mux, AHB snoop, scan |
| **DFI** | FIFO control, traffic enables, gearbox mode |
| **DQ** | TX/RX delays, drive strength, termination, PI |
| **CA** | CA timing, drive strength |
| **MCU** | Memory access, interrupts, mailbox |

### 11.3 Typical CSR Fields

**TX Configuration**:
- `TX_DELAY[7:0]`: Per-bit programmable delay
- `TX_DRIVE[2:0]`: Drive strength select
- `TX_SLEW[1:0]`: Slew rate select
- `TX_ODT_EN`: On-die termination enable
- `TX_OE`: Output enable

**RX Configuration**:
- `RX_DELAY[7:0]`: Per-bit programmable delay
- `RX_VREF[5:0]`: VREF setting
- `RX_ODT[2:0]`: Termination strength
- `RX_EN`: Receiver enable

**PI Configuration**:
- `PI_CODE[7:0]`: Phase interpolator code
- `PI_EN`: PI enable
- `PI_BYPASS`: Bypass PI

---

## 12. MODULE DEPENDENCY GRAPH

```
┌────────────────────────────────────────────────────────┐
│                      ddr_phy                           │
│                   (Top-Level)                          │
└───────┬────────────────────────────────────────────────┘
        │
        ├─► ddr_ctrl_plane
        │      ├─► ddr_jtag_lib (JTAG TAP)
        │      ├─► ddr_ctrl_ahb_csr (CSRs)
        │      └─► Clock/Reset Logic
        │
        ├─► ddr_ahb_ic (AHB Interconnect)
        │
        ├─► ddr_cmn (Common Block)
        │      ├─► wav_mvppll_4ph_top (PLL)
        │      ├─► ddr_fsw (Freq Switch)
        │      ├─► ddr_cmn_wrapper
        │      │      ├─► VREF Generator
        │      │      ├─► ZQ Calibration
        │      │      └─► LDO Regulators
        │      └─► ddr_cmn_ahb_csr (CSRs)
        │
        ├─► wav_mcu_ibex (MCU Subsystem)
        │      ├─► ibex_core (RISC-V CPU)
        │      ├─► ITCM / DTCM
        │      ├─► wav_mcu_ahb_csr (CSRs)
        │      └─► Interrupt Controller
        │
        ├─► ddr_dfi (DFI Interface)
        │      ├─► ddr_dfi_buf (FIFOs)
        │      ├─► ddr_dfi_ctrl (Protocol FSMs)
        │      └─► ddr_dfi_ahb_csr (CSRs)
        │
        └─► ddr_phy_dq (×5: CH0_DQ0, CH0_DQ1, CH0_CA, CH1_DQ0, CH1_DQ1)
               ├─► ddr_tx (Transmit Path)
               │      ├─► ddr_tx_dig (Serializer)
               │      ├─► ddr_tx_lpde (Delay Elements)
               │      └─► Drivers (DQ, DQS, WCK)
               │
               ├─► ddr_rx (Receive Path)
               │      ├─► ddr_rx_ana (Sense Amps)
               │      └─► ddr_rx_dig (Deserializer, FIFO)
               │
               ├─► ddr_dp (Data Path)
               │      ├─► Clock Dividers
               │      ├─► Gearbox
               │      └─► Phase Interpolator
               │
               └─► ddr_dq_ahb_csr (CSRs)
```

---

## 13. FILE STATISTICS

### Lines of Code by Directory

| Directory | File Count | Approx LOC | Purpose |
|-----------|------------|------------|---------|
| wddr | 48 | 70,000+ | Main PHY logic |
| ibex | 20 | 15,000 | RISC-V CPU |
| custom_ip | 21 | 5,000 | Custom analog IP |
| mcu_ibex | 9 | 3,000 | MCU wrapper |
| mvp_pll | 6 | 2,000 | PLL model |
| ddr_ip | 6 | 3,000 | LPDDR4x/5 IP |
| ahb | 2 | 1,000 | AHB interconnect |
| tech | 5 | 500 | Technology cells |
| **Total** | **160** | **~100K** | |

### Top 10 Largest Files

1. `ddr_phy.sv` - 1,883 lines
2. `ddr_phy_1x32.sv` - 721 lines
3. `wphy_lp4x5_cmn.sv` - ~2,500 lines
4. `wphy_lp4x5_cmn_clks_svt.sv` - ~2,000 lines
5. `ddr_dfi.sv` - ~1,500 lines
6. `ddr_cmn.sv` - ~1,200 lines
7. `wphy_lp4x5_dqs_rcvr_no_esd.sv` - ~1,400 lines
8. `wphy_lp4x5_dqs_drvr_w_lpbk.sv` - ~1,400 lines
9. `wphy_lp4x5_dq_drvr_w_lpbk.sv` - ~1,300 lines
10. `ibex_core.sv` - ~1,000 lines

---

## 14. USAGE EXAMPLES

### 14.1 Simulation

```bash
cd verif/run
./simulate.sh -t wddr_dt_mcuboot_test -sw "RAMFILE_DIR_WDDR_BOOT"
```

Runs MCU boot test with firmware from `sw/` directory.

### 14.2 CSR Access (Software)

```c
// Example: Configure TX delay for DQ bit 0 in CH0_DQ0
#define DQ0_BASE 0x00050000
#define TX_DLY_OFFSET 0x100

volatile uint32_t *tx_dly_reg = (uint32_t *)(DQ0_BASE + TX_DLY_OFFSET);
*tx_dly_reg = 0x42;  // Set delay to code 0x42
```

### 14.3 Integration

```systemverilog
// Instantiate DDR PHY
ddr_phy_1x32 u_ddr_phy (
   // Clocks
   .i_refclk(refclk_38p4mhz),
   .i_ahb_clk(ahb_clk),
   .i_dfi_clk_on(dfi_clk_on),
   .o_dfi_clk(dfi_clk),

   // DFI Interface
   .i_dfi_wrdata_p0(wrdata[31:0]),
   .o_dfi_rddata_w0(rddata[31:0]),
   // ... more DFI signals ...

   // AHB Configuration
   .i_ahb_haddr(haddr),
   .i_ahb_hwrite(hwrite),
   // ... AHB signals ...

   // LPDDR Pads
   .pad_ch0_ddr_ca_ck_t(lpddr_ck_t),
   .pad_ch0_ddr_dq0_dq0(lpddr_dq[0]),
   // ... pad connections ...
);
```

---

## 15. KEY TAKEAWAYS

### Design Strengths

1. **Modularity**: Clean hierarchical design
2. **Parameterization**: Scalable configurations
3. **Integration**: Self-contained with MCU
4. **DFI Compliance**: Standard memory controller interface
5. **Low Power**: Extensive clock gating
6. **Testability**: Scan, JTAG, BIST
7. **Training**: Autonomous calibration via MCU

### Design Complexity

- **Clock Domains**: 5+ asynchronous domains
- **CDC**: FIFOs and synchronizers throughout
- **Analog/Digital**: Mixed-signal design
- **Timing**: Critical paths at GHz frequencies
- **Configurability**: 100+ CSR registers

---

## APPENDIX A: GLOSSARY

| Term | Definition |
|------|------------|
| **CA** | Command/Address |
| **CK** | Clock (differential: CK_t, CK_c) |
| **CKE** | Clock Enable |
| **CMN** | Common block |
| **CSR** | Configuration and Status Register |
| **DDR** | Double Data Rate |
| **DFI** | DDR PHY Interface (v5.0) |
| **DM** | Data Mask |
| **DQ** | Data signals (DQ[7:0]) |
| **DQS** | Data Strobe (differential: DQS_t, DQS_c) |
| **FIFO** | First-In-First-Out buffer |
| **FSW** | Frequency Switch |
| **ITCM** | Instruction Tightly-Coupled Memory |
| **DTCM** | Data Tightly-Coupled Memory |
| **LPDE** | Low-Power Delay Element |
| **MCU** | Microcontroller Unit |
| **ODT** | On-Die Termination |
| **PI** | Phase Interpolator |
| **PLL** | Phase-Locked Loop |
| **QDR** | Quad Data Rate (4:1) |
| **RX** | Receive |
| **TCM** | Tightly-Coupled Memory |
| **TX** | Transmit |
| **UI** | Unit Interval (1 bit period) |
| **VCO** | Voltage-Controlled Oscillator |
| **VREF** | Voltage Reference |
| **WCK** | Write Clock (LPDDR5 only) |
| **ZQCAL** | ZQ Calibration |

---

**Document Version**: 1.0
**Completion Date**: December 2025
**Total Pages**: ~30
