# WDDR PHY Subsystems - Detailed RTL Analysis

This document provides line-by-line analysis of major subsystems in the Wavious DDR PHY.

---

## TABLE OF CONTENTS

1. [Common Block (CMN)](#1-common-block-cmn)
2. [DFI Interface Block](#2-dfi-interface-block)
3. [Control Plane](#3-control-plane)
4. [MCU Subsystem](#4-mcu-subsystem)
5. [DQ Slice Architecture](#5-dq-slice-architecture)
6. [TX Path (ddr_tx)](#6-tx-path-ddr_tx)
7. [RX Path (ddr_rx)](#7-rx-path-ddr_rx)
8. [Data Path (ddr_dp)](#8-data-path-ddr_dp)
9. [PLL and Clock Generation](#9-pll-and-clock-generation)

---

## 1. COMMON BLOCK (CMN)

**File**: `rtl/wddr/ddr_cmn.sv`
**Purpose**: Shared resources across all PHY channels

### 1.1 Module Interface (Lines 27-143)

```systemverilog
module ddr_cmn #(
   parameter AWIDTH = 32,              // AHB address width
   parameter DWIDTH = 32,              // AHB data width
   parameter [0:0] SECONDARY_PHY = 1'b0  // Secondary PHY mode
)
```

**Key Parameters**:
- `SECONDARY_PHY`: When set to 1'b1, disables PLL, uses external clocks
- `AWIDTH/DWIDTH`: Standard 32-bit AHB interface widths

### 1.2 Major Interfaces

#### Test and Debug (Lines 34-47)
```systemverilog
input  logic [3:0] i_dtst           // Digital test inputs
output logic       o_dtst           // Digital test output
input  [3:0]       ana_atst_in      // Analog test inputs
input  logic       i_ddr_rstn       // DDR reset (from pad)
```

#### JTAG Boundary Scan (Lines 40-47)
```systemverilog
input  logic i_jtag_tck            // JTAG test clock
input  logic i_jtag_trst_n         // JTAG test reset (active low)
input  logic i_jtag_bsr_mode       // Boundary scan mode
input  logic i_jtag_capture        // Capture DR state
input  logic i_jtag_shift          // Shift DR state
input  logic i_jtag_update         // Update DR state
input  logic i_jtag_tdi            // Test data in
output logic o_jtag_tdo            // Test data out
```

These signals implement IEEE 1149.1 JTAG boundary scan for board-level testing.

#### Freeze Control (Lines 49-54)
```systemverilog
input  i_freeze_n               // Global freeze (active low)
input  logic i_freeze_n_aon     // Always-on domain freeze
input  logic i_freeze_n_hv      // High-voltage domain freeze
output logic o_freeze_n_aon     // Distributed freeze_aon
output logic o_freeze_n_hv      // Distributed freeze_hv
```

Freeze signals are used to hold IO states during test modes or transitions.

#### VREF Distribution (Lines 56-58)
```systemverilog
input  wire ana_vref_in          // VREF input (from external or generator)
output wire ana_vref_out         // VREF output (to channels)
```

VREF is the voltage reference for DQ receivers, typically mid-rail (VDD/2).

#### Clock Distribution (Lines 60-79)
```systemverilog
// Reference clocks
input  logic i_refclk            // Reference clock (38.4 MHz typical)
input  logic i_refclk_alt        // Alternate reference clock
output logic o_pll0_div_clk      // PLL divided clock output

// PLL clocks - input when SECONDARY_PHY=1
input  logic i_pll_clk_0         // 0° phase
input  logic i_pll_clk_1         // 90° phase
input  logic i_pll_clk_2         // 180° phase
input  logic i_pll_clk_3         // 270° phase
input  logic i_vco0_clk          // VCO clock

// PLL clocks - output when SECONDARY_PHY=0 (primary PHY)
output logic o_pll_clk_0         // Distributed to secondary PHYs
output logic o_pll_clk_1
output logic o_pll_clk_2
output logic o_pll_clk_3
output logic o_vco0_clk
```

**Clock Strategy**:
- Primary PHY (SECONDARY_PHY=0): Generates clocks via embedded PLL
- Secondary PHY (SECONDARY_PHY=1): Receives clocks from primary

#### Frequency Switch Interface (Lines 84-95)
```systemverilog
input  logic i_dfi_clk           // DFI clock
input  logic i_dfi_clk_on        // DFI clock enable
input  logic i_dfi_init_start    // DFI initialization start
input  logic i_cmn_switch_done   // Switch done input (from channels)
output logic o_cmn_switch_done   // Switch done output (to channels)
output logic o_cmn_init_complete // Initialization complete
output logic o_cmn_msr           // Mode select register
input  logic i_csp_pi_en         // CSP PI enable input
input  logic i_csp_div_rst_n     // CSP divider reset
output logic o_csp_pi_en         // CSP PI enable output
output logic o_csp_div_rst_n     // CSP divider reset output
```

Frequency switching coordination across channels during DRAM mode changes.

#### PLL Boundary Scan (Lines 97-106)
```systemverilog
input  wire i_bscan_mode         // Boundary scan mode
input  wire i_bscan_tck          // Boundary scan clock
input  wire i_bscan_trst_n       // Boundary scan reset
input  wire i_bscan_capturedr    // Capture data register
input  wire i_bscan_shiftdr      // Shift data register
input  wire i_bscan_updatedr     // Update data register
input  wire i_bscan_tdi          // Test data in
output wire o_bscan_tdo          // Test data out
input  wire i_iddq_mode          // IDDQ test mode
```

Separate boundary scan chain for PLL analog block.

#### AHB Configuration Interface (Lines 120-134)
Standard AHB slave for CSR access to CMN block configuration.

#### Pads (Lines 136-139)
```systemverilog
inout pad_reset_n                // Bidirectional reset pad
inout pad_rext                   // External calibration resistor
inout pad_atb                    // Analog test bus
```

### 1.3 Internal Signal Declarations (Lines 145-196)

```systemverilog
logic vco0_div2_clk, vco1_div2_clk, vco2_div2_clk;  // VCO divided clocks
logic refclk;                                        // Reference clock
logic mvp_reset;                                     // PLL reset
```

**CSR Configuration Signals** (Lines 149-172):
- `fsw_debug_cfg`: Frequency switch debug configuration
- `fsw_csp_0/1_cfg`: Clock/Strobe/PI configuration for FSW
- `pll_cfg`: PLL configuration bus
- `cmn_vref_cfg`: VREF generator configuration
- `cmn_zqcal_cfg`: ZQ calibration configuration
- `cmn_ibias_cfg`: Bias current configuration
- `cmn_ldo_cfg`: LDO (low-dropout regulator) configuration
- `cmn_clk_ctrl_cfg`: Clock control configuration
- `cmn_pmon_*_cfg`: Process monitor configuration
- `ddr_rstn_cfg`: Reset configuration

**PLL Control Signals** (Lines 174-180):
```systemverilog
logic core_reset;                // PLL core reset
logic [1:0] core_vco_sel;        // VCO selection
logic core_gfm_sel;              // Gear-shift mode select
logic core_ready;                // PLL ready
logic core_switch_vco;           // VCO switch trigger
```

### 1.4 Core Logic - PLL Reset (Lines 197-198)

```systemverilog
assign core_reset = 1'b1;  // Force to reset at boot
                           // Leverage SW reset to ensure PLL is programmed properly
```

**Design Decision**: PLL is held in reset at boot. Software must:
1. Configure PLL registers via AHB
2. Release reset via CSR write
3. Wait for PLL lock
4. Enable clock distribution

This ensures PLL is properly configured before use.

### 1.5 Major Sub-Modules

The CMN block instantiates:

1. **Frequency Switch Controller** (`ddr_fsw`): Manages frequency transitions
2. **PLL Wrapper** (`wav_mvppll_4ph_top`): 4-phase PLL with VCO
3. **ZQCAL** (`ddr_custom_lib.ddr_zqcal`): ZQ calibration using external resistor
4. **VREF Generator**: Voltage reference generation
5. **LDO Regulators**: On-chip voltage regulation
6. **Process Monitors**: PVT (process, voltage, temperature) monitoring
7. **CSR Block** (`ddr_cmn_ahb_csr`): Configuration register interface

---

## 2. DFI INTERFACE BLOCK

**File**: `rtl/wddr/ddr_dfi.sv`
**Purpose**: DFI v5.0 protocol implementation, data buffering, clock domain crossing

### 2.1 Module Parameters (Lines 27-61)

```systemverilog
module ddr_dfi #(
   parameter NUM_DFI_CH  = 1,         // Number of DFI channels (1x32, 2x16, etc.)
   parameter NUM_DFI_DQ  = 4,         // Number of DQ lanes per DFI channel
   parameter NUM_PHY_CH  = 2,         // Number of PHY channels (physical)
   parameter NUM_DQ      = 2,         // Number of DQ slices per PHY channel
   parameter NUM_CA      = 1,         // Number of CA slices per PHY channel
   parameter NUM_WPH     = 8,         // Write phases (8 for 1:4 ratio)
   parameter NUM_RPH     = 8,         // Read phases (8 for 1:4 ratio)
   parameter DQ_WIDTH    = 9,         // DQ bus width (8 data + 1 DBI/DM)
   parameter CA_WIDTH    = 11,        // CA bus width
   parameter IG_DEPTH    = 64,        // Ingress FIFO depth
   parameter EG_DEPTH    = 64,        // Egress FIFO depth
   parameter TSWIDTH     = 16,        // Timestamp width
   parameter SWIDTH      = 8,         // Slice width (bits per edge)
   parameter AWIDTH      = 7,         // Address bus width
   parameter SIWIDTH     = 20         // Status interface counter width
)
```

**Width Calculations**:
- `DQ_RWIDTH = NUM_RPH * DQ_WIDTH = 8 * 9 = 72 bits` (read data bus)
- `DQ_WWIDTH = NUM_WPH * DQ_WIDTH = 8 * 9 = 72 bits` (write data bus)
- `DWIDTH = SWIDTH * 2 = 16` (DDR: rising + falling)

### 2.2 Clock Inputs (Lines 74-83)

```systemverilog
input  logic i_ch0_phy_clk         // Channel 0 PHY core clock
input  logic i_ch0_dfiwr_clk_1     // CH0 DFI write clock 1
input  logic i_ch0_dfiwr_clk_2     // CH0 DFI write clock 2
input  logic i_ch0_dfird_clk_1     // CH0 DFI read clock 1
input  logic i_ch0_dfird_clk_2     // CH0 DFI read clock 2
// Similar for CH1
```

**Clock Domains**:
- `phy_clk`: Core PHY clock (from PLL)
- `dfiwr_clk`: Write datapath clocks (generated by DQS slices)
- `dfird_clk`: Read datapath clocks (generated by DQS slices)

### 2.3 DFI Control Signals (Lines 86-115)

```systemverilog
output logic o_ch0_dfidq_wrtraffic      // Write traffic indicator
output logic o_ch0_dfidqs_wrtraffic     // Write DQS traffic
output logic o_ch0_dfica_traffic        // CA traffic indicator
output logic o_ch0_dfick_traffic        // CK traffic indicator
output logic [DEC_DFIGBWIDTH-1:0] o_ch0_dfiwrgb_mode  // Write gearbox mode
output logic [DEC_DFIGBWIDTH-1:0] o_ch0_dfirdgb_mode  // Read gearbox mode
output logic [3:0] o_ch0_dfirdclk_en_pulse_ext        // Read clock enable extension
output logic o_ch0_dfirdclk_en_ovr_sel                // Override select
output logic o_ch0_dfirdclk_en_ovr                    // Override value
```

**Traffic Indicators**: Used by PHY to determine when datapath logic should be active.
**Gearbox Mode**: Configures frequency ratio (1:1, 1:2, 1:4).
**RDCLK_EN Extension**: Extends read clock enable to account for read latency.

### 2.4 DFI IRQ Outputs (Lines 104-115)

```systemverilog
output logic o_ch0_dfi_ibuf_empty_irq      // Ingress buffer empty
output logic o_ch0_dfi_ibuf_full_irq       // Ingress buffer full
output logic o_ch0_dfi_ibuf_overflow_irq   // Ingress buffer overflow
output logic o_ch0_dfi_ebuf_empty_irq      // Egress buffer empty
output logic o_ch0_dfi_ebuf_full_irq       // Egress buffer full
output logic o_ch0_dfi_ebuf_overflow_irq   // Egress buffer overflow
```

Interrupts to MCU for FIFO error conditions.

### 2.5 DFI Update Protocol (Lines 135-142)

```systemverilog
output logic o_dfi_ctrlupd_ack      // Controller update acknowledge
input  logic i_dfi_ctrlupd_req      // Controller update request
output logic o_dfi_phyupd_ack       // PHY update acknowledge
input  logic i_dfi_phyupd_ack       // PHY update ack (from controller)
output logic o_dfi_phyupd_req       // PHY update request
output logic [1:0] o_dfi_phyupd_type  // Update type
```

**DFI Update Mechanism**:
- **Controller Update**: Memory controller requests PHY parameter update
- **PHY Update**: PHY requests controller to pause for internal updates

**Update Types** (typical):
- 2'b00: No update
- 2'b01: DLL update
- 2'b10: Impedance calibration
- 2'b11: Reserved

### 2.6 DFI Status Interface (Lines 144-151)

```systemverilog
input  logic [1:0] i_dfi_freq_fsp        // Frequency set point (0-3)
input  logic [1:0] i_dfi_freq_ratio      // Frequency ratio (1:1, 1:2, 1:4)
input  logic [4:0] i_dfi_frequency       // Operating frequency index
output logic o_dfi_init_complete         // PHY initialization complete
input  logic i_dfi_init_start            // Start initialization
```

**Frequency Set Point**: LPDDR5 supports multiple frequency set points with different timing parameters.

### 2.7 DFI PHY Master Mode (Lines 153-159)

```systemverilog
output logic o_dfi_phymstr_ack           // PHY master ack
input  logic i_dfi_phymstr_ack           // PHY master ack from controller
output logic [1:0] o_dfi_phymstr_cs_state  // Chip select state
output logic o_dfi_phymstr_req           // PHY master request
output logic o_dfi_phymstr_state_sel     // State select
output logic [1:0] o_dfi_phymstr_type    // Request type
```

**PHY Master Mode**: PHY can request control of command bus for:
- Training sequences
- DRAM mode register writes
- Calibration commands

### 2.8 DFI Low Power Interface (Lines 163-171)

```systemverilog
output logic o_dfi_lp_ctrl_ack           // LP control acknowledge
input  logic i_dfi_lp_ctrl_req           // LP control request
input  logic [5:0] i_dfi_lp_ctrl_wakeup  // Wakeup time (clocks)
output logic o_dfi_lp_data_ack           // LP data acknowledge
input  logic i_dfi_lp_data_req           // LP data request
input  logic [5:0] i_dfi_lp_data_wakeup  // Wakeup time (clocks)
```

**Low Power Protocol**:
1. Controller asserts `lp_*_req`
2. PHY acknowledges via `lp_*_ack`
3. PHY/Controller enter low-power state
4. Before traffic, wait `lp_*_wakeup` clocks

### 2.9 DFI Command Interface (Lines 174-229)

Eight phases (p0-p7) for pipelined command/address:

```systemverilog
input  logic i_dfi_reset_n_p0            // Reset per phase
input  logic [AWIDTH-1:0] i_dfi_address_p0  // Address per phase
input  logic [1:0] i_dfi_cke_p0          // Clock enable [rank]
input  logic [1:0] i_dfi_cs_p0           // Chip select [rank]
input  logic i_dfi_dram_clk_disable_p0   // Disable DRAM clock
```

**8-Phase Pipeline**: Allows high-frequency DFI clock with deep pipeline.

### 2.10 DFI Write Data Interface (Lines 231-295)

```systemverilog
input  logic [NUM_DFI_DQ*SWIDTH-1:0] i_dfi_wrdata_p0  // Write data
input  logic i_dfi_parity_in_p0                       // Parity
input  logic [1:0] i_dfi_wrdata_cs_p0                 // Write CS
input  logic [1:0] i_dfi_wck_cs_p0                    // WCK CS (LPDDR5)
input  logic [NUM_DFI_DQ*MWIDTH-1:0] i_dfi_wrdata_mask_p0  // Byte mask
input  logic i_dfi_wrdata_en_p0                       // Write enable
input  logic i_dfi_wck_en_p0                          // WCK enable (LPDDR5)
input  logic [TWIDTH-1:0] i_dfi_wck_toggle_p0         // WCK toggle count
```

**WCK (Write Clock)**: LPDDR5-specific differential clock for write data strobing.
**Write Mask**: Per-byte write enable (0 = write, 1 = mask).

### 2.11 DFI Read Data Interface (Lines 297-337)

```systemverilog
input  logic [1:0] i_dfi_rddata_cs_p0                 // Read CS
input  logic i_dfi_rddata_en_p0                       // Read enable

output logic [NUM_DFI_DQ*SWIDTH-1:0] o_dfi_rddata_w0  // Read data
output logic [NUM_DFI_DQ*MWIDTH-1:0] o_dfi_rddata_dbi_w0  // DBI
output logic o_dfi_rddata_valid_w0                    // Read valid
```

**Read Windows (w0-w7)**: Output data on 8 consecutive windows for pipelining.

### 2.12 Internal Architecture

The DFI block contains:

1. **Ingress FIFOs** (Depth 64):
   - Write data buffering
   - Clock domain crossing: DFI clock → PHY clock
   - Per-channel FIFOs

2. **Egress FIFOs** (Depth 64):
   - Read data buffering
   - Clock domain crossing: PHY clock → DFI clock
   - Per-channel FIFOs

3. **DFI Protocol State Machines**:
   - Update protocol handler
   - PHY master mode controller
   - Low-power handshake

4. **Traffic Generators**:
   - Decode enable signals to generate traffic indicators
   - Optimize power by gating unused logic

5. **CSR Interface** (`ddr_dfi_ahb_csr`):
   - FIFO control
   - Status monitoring
   - IRQ configuration

---

## 3. CONTROL PLANE

**File**: `rtl/wddr/ddr_ctrl_plane.sv`
**Purpose**: Top-level control, clocking, reset, JTAG, interrupts

### 3.1 Module Interface (Lines 25-149)

```systemverilog
module ddr_ctrl_plane #(
   parameter AWIDTH = 32,
   parameter DWIDTH = 32,
   parameter NUM_IRQ = 32
)
```

### 3.2 JTAG TAP Controller (Lines 39-60)

```systemverilog
input  logic i_jtag_tck           // JTAG clock
input  logic i_jtag_trst_n        // JTAG reset
input  logic i_jtag_tms           // Test mode select
input  logic i_jtag_tdi           // Test data in
output logic o_jtag_tdo           // Test data out
```

**JTAG Scan Chains**:
- **DSR (Debug Scan Register)**: Internal register access
- **BSR (Boundary Scan Register)**: IO pad control

```systemverilog
output logic o_jtag_dsr_shift     // DSR shift enable
output logic o_jtag_dsr_capture   // DSR capture enable
output logic o_jtag_dsr_update    // DSR update enable
output logic o_jtag_dsr_mode      // DSR mode select

output logic o_jtag_bsr_shift     // BSR shift enable
output logic o_jtag_bsr_capture   // BSR capture enable
output logic o_jtag_bsr_update    // BSR update enable
output logic o_jtag_bsr_mode      // BSR mode select
```

### 3.3 Test Control (Lines 62-68)

```systemverilog
input  logic i_freeze_n           // Freeze pads (active low)
input  logic i_hiz_n              // High-impedance mode (active low)
input  logic i_iddq_mode          // IDDQ test mode

output logic o_freeze_n           // Distributed freeze
output logic o_hiz_n              // Distributed HiZ
output logic o_iddq_mode          // Distributed IDDQ
```

**Test Modes**:
- **Freeze**: Hold pad states for scan
- **HiZ**: Tristategall pads for board test
- **IDDQ**: Quiescent current test mode

### 3.4 Clock Generation (Lines 70-93)

```systemverilog
input  logic i_refclk             // Reference clock input
input  logic i_refclk_alt         // Alternate reference
input  logic i_pll_clk            // PLL output clock
input  logic i_ahb_extclk         // External AHB clock

output logic o_ref_clk            // Reference clock (gated)
output logic o_mcu_clk            // MCU clock (gated)
output logic o_ahb_clk            // AHB clock (gated)
output logic o_ahb_extclk         // External AHB clock (buffered)

output logic o_ahb_clk_on         // AHB clock enable request
output logic o_ref_clk_on         // Reference clock enable request
input  logic i_dfi_clk_on         // DFI clock enable (from controller)
```

**Clock Gating Strategy**:
- Each domain has enable control
- Clocks gated when domain idle
- Reduces dynamic power

### 3.5 Reset Generation (Lines 76-84)

```systemverilog
input  logic i_phy_rst            // PHY reset input
input  logic i_ahb_extrst         // AHB external reset
input  logic i_ahb_csr_extrst     // AHB CSR reset

output logic o_phy_rst            // PHY reset (synchronized)
output logic o_ref_rst            // Reference clock domain reset
output logic o_mcu_rst            // MCU reset
output logic o_ahb_rst            // AHB clock domain reset
output logic o_ahb_csr_rst        // AHB CSR reset
```

**Reset Topology**:
- Asynchronous assert, synchronous de-assert
- Per-clock-domain reset synchronizers
- CSR reset independent for "warm" resets

### 3.6 Interrupt Aggregation (Lines 99-127)

```systemverilog
output logic o_irq_external                 // External IRQ to MCU
input  logic [NUM_IRQ-1:0] i_irq_fast_int   // Fast interrupts in
output logic [NUM_IRQ-1:0] o_irq_fast_int   // Fast interrupts out
output logic [14:0] o_irq_fast              // Fast IRQ vector
output logic o_irq_nm                       // Non-maskable interrupt
```

**Interrupt Sources** (Lines 105-126):
```systemverilog
input  logic i_irq_pll                      // PLL lock/unlock
input  logic i_irq_ch0_ibuf_empty           // CH0 ingress buffer empty
input  logic i_irq_ch0_ibuf_full            // CH0 ingress buffer full
input  logic i_irq_ch0_ibuf_overflow        // CH0 ingress overflow
input  logic i_irq_ch0_ebuf_empty           // CH0 egress buffer empty
input  logic i_irq_ch0_ebuf_full            // CH0 egress buffer full
input  logic i_irq_ch0_ebuf_overflow        // CH0 egress overflow
// Similar for CH1
input  logic i_irq_init_start               // DFI init start
input  logic i_irq_init_complete            // DFI init complete
input  logic i_irq_ctrlupd_req              // Controller update request
input  logic i_irq_phyupd_ack               // PHY update acknowledge
input  logic i_irq_phymstr_ack              // PHY master ack
input  logic i_irq_lp_ctrl_req              // Low power control request
input  logic i_irq_lp_data_req              // Low power data request
input  logic i_irq_host2mcu_msg_req         // Host message to MCU
input  logic i_irq_mcu2host_msg_ack         // MCU message acknowledged
input  logic [3:0] i_irq_ext                // External interrupts
```

**Interrupt Architecture**:
- All interrupts routed to MCU (Ibex core)
- Configurable masking and priority via CSRs
- Fast interrupts for time-critical events

### 3.7 CSR Block (Lines 155-197)

```systemverilog
ddr_ctrl_ahb_csr #(
   .AWIDTH(AWIDTH),
   .DWIDTH(DWIDTH)
) u_ctrl_plane_csr (
   // AHB slave interface
   .i_hclk(o_ahb_clk),
   .i_hreset(o_ahb_csr_rst),
   // ... AHB signals ...

   // CSR outputs
   .o_ctrl_clk_cfg(ctrl_clk_cfg),               // Clock control
   .i_ctrl_clk_sta(ctrl_clk_sta),               // Clock status
   .o_ctrl_ahb_snoop_cfg(ctrl_ahb_snoop_cfg),   // AHB snooping config
   .o_ctrl_debug_cfg(ctrl_debug_cfg),           // Debug mux config
   // ...
);
```

**CSR Functions**:
- Clock enable/gating control
- AHB bus snooping (debug feature)
- Debug signal mux configuration
- Interrupt mask/status

---

## 4. MCU SUBSYSTEM

**File**: `rtl/mcu_ibex/wav_mcu_ibex.sv`
**Purpose**: Embedded RISC-V processor for autonomous training and calibration

### 4.1 MCU Architecture

The MCU subsystem integrates:

1. **Ibex RISC-V Core** (from lowRISC):
   - RV32IMC instruction set
   - 32-bit Harvard architecture
   - 2-stage pipeline
   - Machine mode only

2. **Instruction TCM (ITCM)**:
   - Tightly-coupled memory
   - Single-cycle access
   - Preloaded with firmware
   - Typical size: 32-64 KB

3. **Data TCM (DTCM)**:
   - Tightly-coupled memory
   - Single-cycle access
   - For firmware data/stack
   - Typical size: 16-32 KB

4. **AHB Master Interface**:
   - MCU can access all PHY CSRs
   - MCU can access external memory (via top-level AHB master)

5. **Interrupt Controller**:
   - Handles 32 fast interrupts
   - External interrupt support
   - Non-maskable interrupt

### 4.2 Firmware Execution Flow

Typical MCU firmware workflow:

1. **Boot Sequence**:
   - MCU released from reset
   - Initialize stack pointer
   - Configure interrupt vectors
   - Initialize PHY CSRs

2. **Initialization**:
   - Configure PLL
   - Wait for PLL lock
   - Configure IO settings
   - Enable clocks

3. **Training Execution**:
   - Triggered by host via CSR write or interrupt
   - Execute calibration algorithms:
     - ZQ calibration
     - Write leveling
     - Read training (DQS centering)
     - VREF training
     - CA training
   - Store results in CSRs

4. **Runtime Operation**:
   - Monitor for DFI events (frequency change, etc.)
   - Execute runtime recalibration
   - Handle error conditions

### 4.3 MCU Memory Map

Typical address map (firmware-defined):

| Address Range | Region | Purpose |
|---------------|--------|---------|
| 0x0000_0000 - 0x0000_FFFF | ITCM | Firmware code |
| 0x0001_0000 - 0x0001_7FFF | DTCM | Firmware data/stack |
| 0x0010_0000 - 0x001F_FFFF | CSR | PHY configuration registers |
| 0x8000_0000 - 0xFFFF_FFFF | External | External memory (via AHB master) |

---

## 5. DQ SLICE ARCHITECTURE

**File**: `rtl/wddr/ddr_phy_dq.sv` (but this is likely generated - need to find actual instances)
**Purpose**: Per-byte datapath including TX, RX, and DP

Each DQ slice handles 9 bits (8 data + 1 DBI/DM).

### 5.1 DQ Slice Components

```
┌─────────────────────────────────────────────────┐
│              DQ SLICE (9 bits)                  │
├─────────────────────────────────────────────────┤
│                                                 │
│  ┌─────────┐  ┌─────────┐  ┌──────────────┐   │
│  │         │  │         │  │              │   │
│  │  TX     │  │  RX     │  │  DP (Clock   │   │
│  │  Path   │  │  Path   │  │  Gen & GB)   │   │
│  │         │  │         │  │              │   │
│  └────┬────┘  └────┬────┘  └──────┬───────┘   │
│       │            │               │           │
│       ├────────────┴───────────────┤           │
│       │                            │           │
│  ┌────▼────────────────────────────▼────┐      │
│  │     PAD INTERFACE (9 DQ + 1 DQS)     │      │
│  └──────────────────────────────────────┘      │
└─────────────────────────────────────────────────┘
```

### 5.2 Key Interfaces

**From DFI** (Write Path):
- `i_dq_sdr[71:0]`: 8 phases × 9 bits = 72-bit SDR write data

**To DFI** (Read Path):
- `o_dq_sdr[71:0]`: 8 phases × 9 bits = 72-bit SDR read data
- `o_dq_sdr_vld[8:0]`: Per-bit valid signals

**Pads**:
- `pad_dq[8:0]`: 9-bit DQ bus (bidirectional)
- `pad_dqs_t/c`: Differential DQS strobe (bidirectional)
- `pad_wck_t/c`: Differential WCK (LPDDR5 only)

### 5.3 Data Flow

**Write Path**:
```
DFI Write Data (72 bits @ DFI clock)
    ↓
DP Gearbox (frequency ratio conversion)
    ↓
TX Serializer (parallel to serial)
    ↓
TX Delay (programmable per-bit deskew)
    ↓
TX Driver
    ↓
DQ Pads
```

**Read Path**:
```
DQ Pads
    ↓
RX Receiver (differential or single-ended)
    ↓
Sense Amplifier (strobed by DQS)
    ↓
RX Delay (programmable per-bit deskew)
    ↓
RX Deserializer (serial to parallel)
    ↓
RX FIFO (phase alignment)
    ↓
DP Gearbox (frequency ratio conversion)
    ↓
DFI Read Data (72 bits @ DFI clock)
```

---

## 6. TX PATH (ddr_tx)

**File**: `rtl/wddr/ddr_tx.sv`
**Purpose**: Transmit datapath with serialization, delay, and driving

### 6.1 Module Parameters (Lines 24-45)

```systemverilog
module ddr_tx #(
   parameter WIDTH = 1,              // Number of bits
   parameter NUM_WDPH = 8,           // Write datapath phases
   parameter NUM_WPH = 8,            // Write gearbox phases
   parameter WWIDTH = NUM_WPH * WIDTH,  // Total write width
   parameter [WIDTH-1:0] SLICE_MASK = '0,  // Enable mask
   parameter [WIDTH-1:0] LPDE_MASK = '0,   // LPDE (delay element) mask
   parameter [WIDTH-1:0] PAD_MASK = '0,    // Pad instance mask
   parameter [WIDTH-1:0] DQS_MASK = '0,    // DQS pad mask
   parameter [WIDTH-1:0] WCK_MASK = '0,    // WCK pad mask
   parameter E0WIDTH = 6,            // Egress buffer control width (analog)
   parameter E1WIDTH = 7,            // Egress buffer control width (digital)
   parameter TX0WIDTH = 16,          // TX IO config width
   parameter [WIDTH-1:0] SE_PAD = '0,   // Single-ended pad mask
   parameter PS_DLY = 10             // Delay per stage (picoseconds)
)
```

### 6.2 Input Clocks (Lines 52-61)

```systemverilog
input  logic [WIDTH-1:0] i_qdr_clk_0       // QDR (4:1) 0° phase
input  logic [WIDTH-1:0] i_qdr_clk_180     // QDR 180° phase
input  logic [WIDTH-1:0] i_ddr_clk_0       // DDR (2:1) 0° phase
input  logic [WIDTH-1:0] i_ddr_clk_180     // DDR 180° phase
input  logic [WIDTH-1:0] i_sdr_clk         // SDR (1:1) clock
input  logic [WIDTH-1:0] i_sdr_clk_b       // SDR clock (inverted)
input  logic [WIDTH-1:0] i_sdr_div2_clk    // SDR/2 clock
input  logic [WIDTH-1:0] i_sdr_div2_clk_b  // SDR/2 clock (inverted)
```

**Clock Modes**:
- **QDR**: 4 bits per clock (rising 0°, falling 0°, rising 180°, falling 180°)
- **DDR**: 2 bits per clock (rising, falling)
- **SDR**: 1 bit per clock

### 6.3 TX Data Path Configuration (Lines 65-83)

```systemverilog
input  logic [FWIDTH*WIDTH-1:0] i_sdr_0_fc_dly   // SDR phase 0 full-cycle delay
input  logic [MXWIDTH*WIDTH-1:0] i_sdr_0_x_sel   // SDR phase 0 mux select
input  logic [WIDTH-1:0] i_sdr_0_pipe_en         // SDR phase 0 pipeline enable
// Similar for sdr_1, sdr_2, sdr_3

input  logic [(MXWIDTH-1)*WIDTH-1:0] i_ddr_0_x_sel  // DDR phase 0 mux select
input  logic [WIDTH-1:0] i_ddr_0_pipe_en            // DDR phase 0 pipeline enable
// Similar for ddr_1
```

**Delay Control**:
- `fc_dly`: Full-cycle delay (coarse adjustment)
- `x_sel`: Phase multiplexer selection
- `pipe_en`: Pipeline stage enable

### 6.4 TX Output (Lines 85)

```systemverilog
input  logic [WWIDTH-1:0] i_sdr              // SDR input data (WIDTH * NUM_WPH)
```

For WIDTH=9, NUM_WPH=8: `i_sdr` is 72 bits.

### 6.5 Pad Control (Lines 86-105)

```systemverilog
input  logic i_freeze_cmn_n           // Freeze control
input  logic i_freeze_n_hv            // High-voltage freeze
input  logic i_hiz_cmn_n              // High-impedance control
input  logic [TX0WIDTH*WIDTH-1:0] i_pad_cfg       // Per-pad configuration
input  logic [TX1WIDTH-1:0] i_pad_cmn_cfg         // Common pad configuration
input  logic i_pad_cmn_oe             // Common output enable
input  logic i_pad_cmn_wck_oe         // Common WCK output enable
input  logic i_pad_cmn_ie             // Common input enable
```

**Pad Configuration** (typical):
- Drive strength
- Slew rate
- Pull-up/pull-down
- ODT (on-die termination)

### 6.6 JTAG/Loopback (Lines 95-105)

```systemverilog
input  logic i_pad_bscan_cmn_n        // Boundary scan mode (active low)
input  logic i_pad_bscan_cmn_oe       // Boundary scan output enable
input  logic i_pad_bscan_cmn_ie       // Boundary scan input enable
input  logic [WIDTH-1:0] i_pad_bscan_t  // Boundary scan data (true)
input  logic [WIDTH-1:0] i_pad_bscan_c  // Boundary scan data (complement)
output logic [WIDTH-1:0] o_pad_lpbk_t   // Loopback data (true)
output logic [WIDTH-1:0] o_pad_lpbk_c   // Loopback data (complement)
output logic [WIDTH-1:0] o_pad_eg_t     // Egress data to RX
output logic [WIDTH-1:0] o_pad_eg_c     // Egress data to RX (complement)
```

**Loopback Modes**:
- Internal loopback: TX → RX without going to pad
- External loopback: TX → Pad → RX
- JTAG override: Control pads directly via boundary scan

### 6.7 Pads (Lines 104-105)

```systemverilog
inout  wire [WIDTH-1:0] pad_t         // Pad true
inout  wire [WIDTH-1:0] pad_c         // Pad complement
```

Differential signaling for noise immunity.

### 6.8 TX Clock Buffering (Lines 110-131)

```systemverilog
logic [WIDTH-1:0] qdr_clk_0, qdr_clk_180;
logic [WIDTH-1:0] ddr_clk_0, ddr_clk_180;
logic [WIDTH-1:0] sdr_clk, sdr_clk_b;
logic [WIDTH-1:0] sdr_div2_clk, sdr_div2_clk_b;

ddr_wcm_bufx8 u_qdr_clk_0 (.i_a(i_qdr_clk_0), .o_z(qdr_clk_0));
// ... similar for other clocks ...
```

**Clock Buffering**: Adds drive strength to distribute clocks to multiple flops.

### 6.9 TX Digital Block (Lines 142-onwards)

Instantiates `ddr_tx_dig` which performs:
- Data serialization (parallel → serial)
- Phase selection and delay
- Gearbox operation

Then instantiates per-bit analog blocks (LPDE, drivers).

---

## 7. RX PATH (ddr_rx)

**File**: `rtl/wddr/ddr_rx.sv`
**Purpose**: Receive datapath with capture, deserialization, deskew

### 7.1 Module Parameters (Lines 24-42)

```systemverilog
module ddr_rx #(
   parameter DQS_TYPE = 0,           // 1: DQS type (no RX digital logic)
   parameter WIDTH = 1,              // Number of bits
   parameter A0WIDTH = 20,           // Sense amp config width
   parameter A1WIDTH = 4,            // Sense amp common config width
   parameter A2WIDTH = 32,           // Sense amp delay config width
   parameter NUM_RDPH = 8,           // Read datapath phases
   parameter NUM_RPH = 8,            // Read FIFO phases
   parameter RDWIDTH = NUM_RDPH * WIDTH,  // Read datapath width
   parameter RWIDTH = NUM_RPH * WIDTH,    // Read FIFO width
   parameter RX0WIDTH = 8,           // RX IO config width (per-bit)
   parameter RX1WIDTH = 8,           // RX IO config width (common)
   parameter [WIDTH-1:0] PAD_MASK = '0,    // Pad instance mask
   parameter [WIDTH-1:0] SLICE_MASK = '0,  // Slice instance mask
   parameter [WIDTH-1:0] SE_PAD = '0,      // Single-ended pad mask
   parameter PS_DLY = 10,            // Delay per stage (picoseconds)
   parameter FIFO_DEPTH = 8,         // RX FIFO depth
   parameter FREN_WIDTH = 1*2+1,     // FIFO read enable width
   parameter [0:0] SLICE_FIFO = 1'b1 // Enable slice FIFO
)
```

### 7.2 RX Clock Inputs (Lines 44-49)

```systemverilog
input  logic i_rst                    // Reset
input  logic i_csp_div_rst_n          // CSP divider reset
input  logic i_rdqs_clk_0             // RX DQS clock 0°
input  logic i_rdqs_clk_180           // RX DQS clock 180°
input  logic i_sdr_clk                // SDR clock
input  logic i_phy_clk                // PHY clock
```

**RDQS Clock**: Generated from incoming DQS strobe, used to capture data.

### 7.3 Gearbox Configuration (Lines 51-52)

```systemverilog
input  logic [DEC_DGBWIDTH-1:0] i_rgb_mode   // Read gearbox mode
input  fgb_t i_fgb_mode                      // Fine gearbox mode
```

### 7.4 Sense Amplifier Configuration (Lines 54-58)

```systemverilog
input  logic ana_vref                        // Analog VREF
input  logic i_sa_cmn_en                     // Sense amp common enable
input  logic [A0WIDTH*WIDTH-1:0] i_sa_cfg    // Per-bit SA config
input  logic [A1WIDTH-1:0] i_sa_cmn_cfg      // Common SA config
input  logic [A2WIDTH*WIDTH-1:0] i_sa_dly_cfg  // Per-bit SA delay config
```

**Sense Amplifier**: High-gain differential amplifier that resolves small voltage swings on DQ.

### 7.5 RX Outputs (Lines 60-66)

```systemverilog
output logic [4*WIDTH-1:0] o_sa              // Sense amp outputs
output logic [RWIDTH-1:0] o_sdr              // SDR output data
output logic o_sdr_vld                       // SDR data valid
output logic o_empty_n                       // FIFO not empty
input  logic [FREN_WIDTH-1:0] i_read         // FIFO read enable
input  logic i_clr                           // FIFO clear
input  logic i_read_mask                     // FIFO read mask
```

**Sense Amp Output**: 4 phases × WIDTH bits for observability.

### 7.6 Pad Configuration (Lines 68-72)

```systemverilog
input  logic [RX0WIDTH*WIDTH-1:0] i_pad_cfg    // Per-pad RX config
input  logic [RX1WIDTH-1:0] i_pad_cmn_cfg      // Common RX config
input  logic i_pad_cmn_ie                      // Common input enable
input  logic i_pad_cmn_re                      // Common receiver enable
```

**RX Configuration** (typical):
- Input termination (ODT)
- Receiver bias
- ESD protection settings

### 7.7 RX Analog Block (Lines 92-128)

```systemverilog
ddr_rx_ana #(
   .WIDTH(WIDTH),
   .A0WIDTH(A0WIDTH),
   ...
) u_rx_ana (
   .i_rdqs_clk_0(rdqs_clk_0),
   .i_rdqs_clk_180(rdqs_clk_180),
   .ana_vref(ana_vref),
   .i_sa_cmn_en(i_sa_cmn_en),
   .i_sa_cfg(i_sa_cfg),
   .i_sa_dly_cfg(i_sa_dly_cfg),
   .o_xdr_0(xdr_0),              // Output: captured data 0°
   .o_xdr_180(xdr_180),          // Output: captured data 180°
   .pad_t(pad_t),
   .pad_c(pad_c)
);
```

**RX Analog Functions**:
1. Differential receiver
2. Sense amplifier (strobed by DQS)
3. Programmable delay for deskew
4. Output latches

### 7.8 RX Digital Block (Lines 130-175)

```systemverilog
generate
if (DQS_TYPE) begin: NO_RX_DIG
   // Tie outputs to 0 (DQS slices don't need RX digital)
   ddr_wcm_tielo u_tielo_0 [4*WIDTH-1:0] (.o_z(o_sa));
   ddr_wcm_tielo u_tielo_1 [RWIDTH-1:0] (.o_z(o_sdr));
   ddr_wcm_tielo u_tielo_2 (.o_z(o_sdr_vld));
   ddr_wcm_tielo u_tielo_3 (.o_z(o_empty_n));
end
else begin: RX_DIG
   ddr_rx_dig #(
      .WIDTH(WIDTH),
      .NUM_RDPH(NUM_RDPH),
      .NUM_RPH(NUM_RPH),
      ...
   ) u_rx_dig (
      .i_rdqs_clk_0(rdqs_clk_0),
      .i_rdqs_clk_180(rdqs_clk_180),
      .i_sdr_clk(i_sdr_clk),
      .i_phy_clk(i_phy_clk),
      .i_rgb_mode(i_rgb_mode),
      .i_fgb_mode(i_fgb_mode),
      .i_xdr_0(xdr_0),
      .i_xdr_180(xdr_180),
      .o_sa(o_sa),
      .o_sdr(o_sdr),
      .o_sdr_vld(o_sdr_vld),
      .o_empty_n(o_empty_n),
      .i_read(i_read),
      .i_clr(i_clr)
   );
end
endgenerate
```

**RX Digital Functions**:
1. Deserialization (DDR → SDR)
2. Phase alignment FIFO
3. Gearbox (frequency ratio conversion)
4. Valid generation

**DQS_TYPE Optimization**: DQS slices don't need RX deserialization logic, so it's disabled to save area/power.

---

## 8. DATA PATH (ddr_dp)

**File**: `rtl/wddr/ddr_dp.sv`
**Purpose**: Gearbox, clock generation, phase interpolation

The `ddr_dp` module handles:

1. **Clock Generation**:
   - Phase interpolation for fine delay control
   - Clock division (÷2, ÷4) for frequency ratio support
   - Multi-phase clock generation (0°, 90°, 180°, 270°)

2. **Gearbox**:
   - Converts data width based on frequency ratio
   - Example: 1:4 ratio converts 32 bits @ DFI clock → 8 bits × 4 phases @ PHY clock

3. **Phase Interpolation**:
   - Adjusts clock phase in small increments
   - Used for write leveling and read training
   - Typical resolution: 128 or 256 steps per UI (unit interval)

4. **DQS/WCK Generation**:
   - Generates differential DQS strobe for write operations
   - Generates WCK (write clock) for LPDDR5
   - Preamble/postamble insertion

---

## 9. PLL AND CLOCK GENERATION

**Files**:
- `rtl/mvp_pll/*.v` (PLL analog model)
- `rtl/wddr/ddr_fsw.sv` (frequency switch controller)

### 9.1 PLL Architecture

The MVP (Multi-VCO PLL) supports:

1. **Reference Input**: 38.4 MHz (typical)
2. **VCO Range**:
   - VCO0: ~1.5 - 3.2 GHz
   - Supports LPDDR4x @ 4266 Mbps (2133 MHz)
   - Supports LPDDR5 @ 6400 Mbps (3200 MHz)

3. **Output Phases**: 0°, 90°, 180°, 270°

4. **Frequency Synthesis**:
   - Integer-N divider
   - Typical formula: `VCO_freq = REF_freq * (FBDIV / REFDIV)`
   - Example: `2112 MHz = 38.4 MHz * (55 / 1)`

### 9.2 Clock Distribution Tree

```
PLL VCO (e.g., 2112 MHz)
    ├─→ ÷1 → 2112 MHz (Core PHY Clock)
    ├─→ ÷2 → 1056 MHz (Optional)
    └─→ ÷4 → 528 MHz (DFI Clock for 1:4 ratio)
```

### 9.3 Frequency Switch Controller (ddr_fsw)

Manages smooth transitions between frequencies:

1. **Pre-Switch**:
   - Disable traffic
   - Drain FIFOs
   - Pause IO

2. **Switch**:
   - Reprogram PLL (or switch VCO)
   - Wait for lock
   - Recalibrate dividers

3. **Post-Switch**:
   - Re-enable clocks
   - Resume traffic

---

## CONCLUSION

This document provides detailed RTL-level analysis of the WDDR PHY subsystems. Each subsystem is carefully designed to support high-speed LPDDR4x/5 operation with features like:

- **Modularity**: Clean interfaces between blocks
- **Parameterization**: Scalable to different configurations
- **Clock Domain Crossing**: Proper CDC handling with FIFOs and synchronizers
- **Training Support**: Embedded MCU and programmable delays
- **Low Power**: Extensive clock gating and power modes
- **DFT**: Scan, JTAG, BIST support

---

**Next Steps**:
- Analyze custom IP blocks (sense amps, drivers, delay cells)
- Review timing constraints and clock relationships
- Examine training algorithms in MCU firmware
- Study integration with memory controller

---

**Document Version**: 1.0
**Last Updated**: 2025
