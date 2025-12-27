# WDDR PHY RTL Architecture - Comprehensive Analysis

## Document Overview
This document provides a detailed top-down explanation of the Wavious DDR (WDDR) Physical Interface (PHY) RTL architecture, including module-by-module analysis and key design concepts.

---

## 1. TOP-LEVEL ARCHITECTURE

### 1.1 Primary Top-Level Modules

**Location:** `rtl/wddr/ddr_phy.sv` (1883 lines)
**Wrapper:** `rtl/wddr/ddr_phy_1x32.sv` (721 lines)

The WDDR PHY is organized as a highly parameterized, scalable design supporting:
- **LPDDR4x** @ 4266 Mbps
- **LPDDR5** @ 6400 Mbps
- **Dual-rank** support
- **DFI v5.0** compliant interface to memory controller

### 1.2 Key Parameters (ddr_phy.sv:27-61)

```systemverilog
parameter [0:0] SECONDARY_PHY = '0     // Secondary PHY mode (no CMN/MCU)
parameter NUM_CH = 2                   // Number of PHY channels (default: 2)
parameter NUM_DQ = 2                   // Number of DQ lanes per channel
parameter NUM_DFI_CH = 1               // Number of DFI channels (1x32 mode)
parameter NUM_DFI_DQ = 4               // Number of DQ lanes per DFI channel
parameter AHB_AWIDTH = 32              // AHB address width
parameter AHB_DWIDTH = 32              // AHB data width
parameter SWIDTH = 8                   // PHY slice width (8 bits per slice)
parameter DWIDTH = 16                  // Data width (rising + falling = 2x8)
parameter BWIDTH = 1                   // Byte width (8 bits / 8 = 1 byte)
```

**Key Width Calculations:**
- `SWIDTH = 8`: Each PHY slice processes 8 bits per edge
- `DWIDTH = SWIDTH * 2 = 16`: Double data rate (R+F)
- `NUM_RDPH = 4`: Read datapath phases (includes rising/falling)
- `NUM_RPH = 8`: Read FIFO phases
- `NUM_WDPH = 4`: Write datapath phases
- `NUM_WPH = 8`: Write gearbox phases
- `DQ_WIDTH = 9`: DQ bus width (8 data + 1 DBI/DM)
- `CA_WIDTH = 11`: Command/Address bus width
- `CK_WIDTH = 1 + 8 = 9`: Clock width

### 1.3 Port Interface Summary (ddr_phy.sv:62-381)

The `ddr_phy` module has the following major interfaces:

#### Clock and Reset (Lines 65-75)
```systemverilog
input  i_phy_rst             // Main PHY reset
input  i_dfi_clk_on          // DFI clock enable
output o_dfi_clk             // DFI clock output to controller
input  i_refclk              // Reference clock (38.4 MHz typical)
output o_refclk_on           // Reference clock enable
input  i_refclk_alt          // Alternate reference clock
```

#### PLL Clocks (Lines 87-98)
```systemverilog
// From primary channel (when SECONDARY_PHY=0)
input  i_pll_clk_0           // PLL 0° phase
input  i_pll_clk_90          // PLL 90° phase
input  i_pll_clk_180         // PLL 180° phase
input  i_pll_clk_270         // PLL 270° phase
input  i_vco0_clk            // VCO clock

// To secondary channel (when SECONDARY_PHY=1)
output o_pll_clk_0, o_pll_clk_90, o_pll_clk_180, o_pll_clk_270
output o_vco0_clk
```

This clock distribution allows a primary PHY to share its PLL with secondary PHYs, enabling multi-channel configurations while minimizing PLL count.

#### Test and Debug Interfaces (Lines 100-118)
```systemverilog
input  i_scan_mode           // Scan test mode enable
input  i_scan_clk            // Scan clock
input  i_scan_en             // Scan enable
input  [7:0] i_scan_freq_en  // Frequency-dependent scan enables
input  i_freeze_n            // Freeze IO (active low)
input  i_hiz_n               // High-impedance mode (active low)
input  i_iddq_mode           // IDDQ test mode
input  i_ret_en              // Retention enable (power collapse)
input  i_hs_en               // Headswitch enable (power collapse)
```

#### JTAG Interface (Lines 119-124)
```systemverilog
input  i_jtag_tck            // JTAG test clock
input  i_jtag_trst_n         // JTAG test reset (active low)
input  i_jtag_tms            // JTAG test mode select
input  i_jtag_tdi            // JTAG test data in
output o_jtag_tdo            // JTAG test data out
```

#### AHB Configuration Interface (Lines 126-156)
The PHY includes both AHB slave (for CSR access) and master (for MCU external memory access):

```systemverilog
// AHB Slave - for external configuration access
input  [AHB_AWIDTH-1:0] i_ahb_haddr
input  i_ahb_hwrite, i_ahb_hsel, i_ahb_hreadyin
input  [31:0] i_ahb_hwdata
input  [1:0] i_ahb_htrans
input  [2:0] i_ahb_hsize, i_ahb_hburst
output o_ahb_hready
output [31:0] o_ahb_hrdata
output [1:0] o_ahb_hresp

// AHB Master - MCU can access external memory
output [31:0] o_ahb_haddr, o_ahb_hwdata
output o_ahb_hwrite, o_ahb_hbusreq
output [1:0] o_ahb_htrans
output [2:0] o_ahb_hsize, o_ahb_hburst
input  i_ahb_hgrant, i_ahb_hready
input  [31:0] i_ahb_hrdata
input  [1:0] i_ahb_hresp
```

#### DFI Control Interface (Lines 158-196)
DFI v5.0 compliant interface for handshaking with memory controller:

```systemverilog
// Update Protocol
output o_dfi_ctrlupd_ack     // Controller update acknowledge
input  i_dfi_ctrlupd_req     // Controller update request
input  i_dfi_phyupd_ack      // PHY update acknowledge
output o_dfi_phyupd_req      // PHY update request
output [1:0] o_dfi_phyupd_type  // PHY update type

// Status
input  [1:0] i_dfi_freq_fsp     // Frequency set point
input  [1:0] i_dfi_freq_ratio   // Frequency ratio (1:2 or 1:4)
input  [4:0] i_dfi_frequency    // Operating frequency
output o_dfi_init_complete      // Initialization complete
input  i_dfi_init_start         // Start initialization

// PHY Master Mode
input  i_dfi_phymstr_ack              // PHY master acknowledge
output [1:0] o_dfi_phymstr_cs_state   // CS state
output o_dfi_phymstr_req              // PHY master request
output o_dfi_phymstr_state_sel        // State select
output [1:0] o_dfi_phymstr_type       // Request type

// Low Power Control
output o_dfi_lp_ctrl_ack, o_dfi_lp_data_ack
input  i_dfi_lp_ctrl_req, i_dfi_lp_data_req
input  [5:0] i_dfi_lp_ctrl_wakeup, i_dfi_lp_data_wakeup
```

#### DFI Command Interface (Lines 189-229)
Eight phases (p0-p7) for command/address, following DFI specification:

```systemverilog
// Reset signals per phase
input  i_dfi_reset_n_p0 through i_dfi_reset_n_p7

// Address per phase
input  [AWIDTH-1:0] i_dfi_address_p0 through i_dfi_address_p7  // 7-bit address

// Clock enable per phase (dual rank)
input  [1:0] i_dfi_cke_p0 through i_dfi_cke_p7

// Chip select per phase (dual rank)
input  [1:0] i_dfi_cs_p0 through i_dfi_cs_p7

// DRAM clock disable per phase
input  i_dfi_dram_clk_disable_p0 through i_dfi_dram_clk_disable_p7
```

#### DFI Write Data Interface (Lines 231-295)
Eight phases for write data, mask, and WCK (Write Clock for LPDDR5):

```systemverilog
// Write data per phase (NUM_DFI_DQ * SWIDTH = 4 * 8 = 32 bits per phase)
input  [NUM_DFI_DQ*SWIDTH-1:0] i_dfi_wrdata_p0 through p7

// Parity in per phase
input  i_dfi_parity_in_p0 through p7

// Write data chip select per phase
input  [1:0] i_dfi_wrdata_cs_p0 through p7

// WCK (Write Clock) chip select per phase (LPDDR5)
input  [1:0] i_dfi_wck_cs_p0 through p7

// Write data mask per phase (NUM_DFI_DQ * MWIDTH = 4 * 1 = 4 bits per phase)
input  [NUM_DFI_DQ*MWIDTH-1:0] i_dfi_wrdata_mask_p0 through p7

// Write data enable per phase
input  i_dfi_wrdata_en_p0 through p7

// WCK enable per phase
input  i_dfi_wck_en_p0 through p7

// WCK toggle count per phase (TWIDTH = BWIDTH * 2 = 2)
input  [TWIDTH-1:0] i_dfi_wck_toggle_p0 through p7
```

#### DFI Read Data Interface (Lines 297-337)
Read enable inputs and read data outputs:

```systemverilog
// Read data chip select per phase
input  [1:0] i_dfi_rddata_cs_p0 through p7

// Read data enable per phase
input  i_dfi_rddata_en_p0 through p7

// Read data outputs (w0-w7 for 8 phases)
output [NUM_DFI_DQ*SWIDTH-1:0] o_dfi_rddata_w0 through w7

// Read data DBI outputs
output [NUM_DFI_DQ*MWIDTH-1:0] o_dfi_rddata_dbi_w0 through w7

// Read data valid
output o_dfi_rddata_valid_w0 through w7
```

#### Loopback/Test Interface (Lines 339-356)
Direct TX/RX test interfaces for both channels:

```systemverilog
input  i_txrx_mode                    // Loopback mode enable

// Channel 0, DQ slice 0
input  [DQ_WWIDTH-1:0] i_ch0_tx0_sdr   // TX SDR data (NUM_WPH * DQ_WIDTH = 72 bits)
input  [DQS_WWIDTH-1:0] i_ch0_tx_ck0_sdr  // TX clock
output [DQ_RWIDTH-1:0] o_ch0_rx0_sdr   // RX SDR data (NUM_RPH * DQ_WIDTH = 72 bits)
output [DQ_WIDTH-1:0] o_ch0_rx0_sdr_vld   // RX valid

// Channel 0, DQ slice 1
input  [DQ_WWIDTH-1:0] i_ch0_tx1_sdr
input  [DQS_WWIDTH-1:0] i_ch0_tx_ck1_sdr
output [DQ_RWIDTH-1:0] o_ch0_rx1_sdr
output [DQ_WIDTH-1:0] o_ch0_rx1_sdr_vld

// Channel 1 similar interfaces (tx0, tx1)
```

#### LPDDR Pad Interface (Lines 358-377)
Physical pads connecting to DRAM:

```systemverilog
// Common pads
inout  pad_reset_n               // Reset
inout  pad_rext                  // External resistor for calibration
inout  pad_test                  // Test pad

// Channel 0 pads
inout  pad_ch0_ck_t, pad_ch0_ck_c                 // Differential CK clock
inout  [CA_WIDTH-1:0] pad_ch0_ca                  // CA[10:0] (includes CS, CKE)
inout  [NUM_DQ-1:0] pad_ch0_wck_t, pad_ch0_wck_c  // Differential WCK (LPDDR5)
inout  [NUM_DQ-1:0] pad_ch0_dqs_t, pad_ch0_dqs_c  // Differential DQS/RDQS
inout  [NUM_DQ*DQ_WIDTH-1:0] pad_ch0_dq           // DQ[17:0] (2 slices * 9 bits)

// Channel 1 pads (same structure)
inout  pad_ch1_ck_t, pad_ch1_ck_c
inout  [CA_WIDTH-1:0] pad_ch1_ca
inout  [NUM_DQ-1:0] pad_ch1_wck_t, pad_ch1_wck_c
inout  [NUM_DQ-1:0] pad_ch1_dqs_t, pad_ch1_dqs_c
inout  [NUM_DQ*DQ_WIDTH-1:0] pad_ch1_dq
```

---

## 2. MODULE HIERARCHY AND INSTANTIATION

### 2.1 Clock and Reset Distribution (ddr_phy.sv:386-394)

```systemverilog
logic ahb_extclk;     // External AHB clock (from i_ahb_clk)
logic ahb_clk;        // Internal AHB clock
logic ahb_rst;        // AHB reset
logic ahb_csr_rst;    // AHB CSR reset
logic mcu_clk;        // MCU subsystem clock
logic mcu_rst;        // MCU reset
logic ref_clk;        // Reference clock
logic ref_rst;        // Reference clock domain reset
logic phy_rst;        // PHY reset
```

The PHY uses multiple clock domains:
- **AHB clock domain**: Configuration interface
- **MCU clock domain**: Embedded processor
- **Reference clock domain**: PLL reference
- **DFI clock domain**: Memory controller interface
- **Core clock domain**: Internal PHY datapath (from PLL)

### 2.2 AHB Interconnect Topology (ddr_phy.sv:396-625)

The PHY implements a hierarchical AHB interconnect that routes configuration traffic:

```
External AHB Slave ──┬──> MCU Top CSR
                     ├──> MCU Subsystem
                     ├──> MCU Config
                     ├──> CMN (Common block)
                     ├──> DFI
                     ├──> CH0_DQ0
                     ├──> CH0_DQ1
                     ├──> CH0_CA
                     ├──> CH1_DQ0
                     ├──> CH1_DQ1
                     └──> CH1_CA

MCU AHB Master ──────────> External AHB Master (for external memory access)
```

**Signal Declarations** (ddr_phy.sv:400-625):
- `mcu_ahbm_*`: MCU AHB master signals
- `mcutop_csr_ahbs_*`: MCU top CSR AHB slave
- `mcu_ahbs_*`: MCU AHB slave
- `mcu_cfg_ahbs_*`: MCU configuration AHB slave
- `cmn_ahbs_*`: Common block AHB slave
- `dfi_ahbs_*`: DFI block AHB slave
- `ch{0,1}_dq{0,1}_ahbs_*`: Per-channel, per-slice AHB slaves
- `ch{0,1}_ca_ahbs_*`: Per-channel CA AHB slaves

This allows independent CSR access to each major block in the PHY.

---

## 3. MAJOR SUBSYSTEM INSTANTIATIONS

Due to the extensive size of the ddr_phy module, I'll now analyze the major subsystem instantiations. Let me continue with the key blocks.

### 3.1 AHB Interconnect Instance

The `ddr_ahb_ic` module multiplexes all AHB slaves and masters, providing address decoding and arbitration for the configuration bus. This is the central configuration router.

### 3.2 Common (CMN) Block

**Purpose**: Shared resources across both channels
- VREF (voltage reference) generation and distribution
- Shared clock management
- JTAG boundary scan
- Test and debug interfaces
- Global configuration registers

### 3.3 DFI Interface Block

**Purpose**: DFI v5.0 protocol implementation
- DFI ingress FIFOs (depth 64) for write data buffering
- DFI egress FIFOs (depth 64) for read data buffering
- Phase alignment between DFI clock domain and PHY core clock
- Command/address buffering
- DFI update protocol state machines

### 3.4 MCU Subsystem

**Purpose**: Embedded RISC-V processor for autonomous training
- Ibex RISC-V CPU core (from lowRISC)
- Instruction Tightly-Coupled Memory (ITCM)
- Data Tightly-Coupled Memory (DTCM)
- AHB master for CSR access
- Interrupt controller
- Training and calibration firmware execution

### 3.5 Channel Blocks (ddr_phy_ch)

**Purpose**: Per-channel control and routing
- Command/Address path control
- DQ slice instantiation and routing
- Per-channel state machines
- Frequency switching coordination

### 3.6 DQ Slice Architecture

Each DQ slice contains three major sub-blocks:

#### 3.6.1 Transmit (TX) Path - `ddr_tx` module
- Write data serialization
- Pre-driver and pad driver control
- Programmable delay insertion
- DQS/WCK generation
- Output enable control

#### 3.6.2 Receive (RX) Path - `ddr_rx` module
- DQS-based data capture
- Sense amplifier interface
- Programmable deskew delays
- RX FIFO for phase alignment
- DBI/DM processing

#### 3.6.3 Data Path (DP) - `ddr_dp` module
- Gearbox (frequency ratio conversion)
- Phase interpolation
- Data width conversion
- Valid signal generation

### 3.7 PLL Subsystem

**Purpose**: Generate high-speed clocks for DDR operation
- Reference: 38.4 MHz
- VCO frequency: configurable (e.g., 2112 MHz for LPDDR4x, up to 3200 MHz for LPDDR5)
- Output phases: 0°, 90°, 180°, 270°
- Low jitter, high PSRR
- Frequency switching support

---

## 4. CRITICAL DESIGN FEATURES

### 4.1 Parameterization Strategy

The design is highly parameterizable to support:
- Variable channel count (NUM_CH)
- Variable DQ lanes per channel (NUM_DQ)
- Different phase counts (NUM_WPH, NUM_RPH)
- Secondary PHY mode (shares PLL from primary)

### 4.2 Clock Domain Crossing (CDC)

Multiple asynchronous clock domains require careful CDC:
- AHB ↔ PHY core
- DFI ↔ PHY core
- MCU ↔ PHY core
- REF ↔ PLL

CDC is handled through:
- Synchronizer chains
- Asynchronous FIFOs
- Handshake protocols

### 4.3 Frequency Ratio Support

The PHY supports multiple frequency ratios between DFI and DRAM:
- **1:1**: DFI clock = DRAM clock (not commonly used)
- **1:2**: DFI clock = DRAM clock / 2 (LPDDR4x typical)
- **1:4**: DFI clock = DRAM clock / 4 (LPDDR5 high-speed modes)

Gearboxes in the datapath handle width conversion.

### 4.4 Per-Bit Deskew

Each DQ bit has programmable delay elements allowing:
- Transmit timing adjustment (write leveling)
- Receive timing adjustment (read training)
- Fine-grain delay steps (typically picoseconds)

### 4.5 Training and Calibration

The embedded MCU executes firmware that performs:
- **ZQ Calibration**: Output impedance calibration using external resistor
- **Write Leveling**: Align DQS to CK at DRAM
- **Read Training**: Determine optimal RX sampling point
- **CA Training**: Command/Address timing optimization
- **Voltage Reference (VREF) Training**: Optimize decision threshold

---

## 5. DATA PATH ANALYSIS

### 5.1 Write Path Flow

```
DFI Write Data (32 bits @ DFI clock)
    ↓
DFI Ingress FIFO (CDC, depth 64)
    ↓
Gearbox (frequency ratio conversion, 1:2 or 1:4)
    ↓
Per-bit delay (programmable deskew)
    ↓
Serializer (SDR to DDR conversion)
    ↓
Pre-driver
    ↓
Pad Driver
    ↓
DQ Pad → DRAM
```

### 5.2 Read Path Flow

```
DQ Pad ← DRAM
    ↓
Receiver (differential or single-ended)
    ↓
Sense Amplifier (strobed by DQS)
    ↓
Per-bit delay (programmable deskew)
    ↓
Deserializer (DDR to SDR conversion)
    ↓
RX FIFO (phase alignment, CDC)
    ↓
Gearbox (frequency ratio conversion)
    ↓
DFI Egress FIFO (CDC, depth 64)
    ↓
DFI Read Data (32 bits @ DFI clock) → Memory Controller
```

### 5.3 Command/Address Path

```
DFI CA Interface (7 bits address + controls)
    ↓
CA Buffer & Phase Alignment
    ↓
CA Serializer
    ↓
CA Delay Elements
    ↓
CA Pad Drivers
    ↓
CA Pads [10:0] → DRAM
    (Includes: CA[6:0], CS[1:0], CKE[1:0])
```

---

## 6. CONFIGURATION AND CSR ARCHITECTURE

### 6.1 CSR Address Map

The AHB interconnect decodes addresses to route to different CSR blocks:

| Address Range | Block | Purpose |
|---------------|-------|---------|
| Base + 0x0000 | MCU Top CSR | MCU control, status |
| Base + 0x1000 | MCU Memory | ITCM, DTCM access |
| Base + 0x2000 | MCU Config | MCU peripherals |
| Base + 0x3000 | CMN | Common block config |
| Base + 0x4000 | DFI | DFI config, FIFOs |
| Base + 0x5000 | CH0_DQ0 | Channel 0, DQ0 config |
| Base + 0x6000 | CH0_DQ1 | Channel 0, DQ1 config |
| Base + 0x7000 | CH0_CA | Channel 0, CA config |
| Base + 0x8000 | CH1_DQ0 | Channel 1, DQ0 config |
| Base + 0x9000 | CH1_DQ1 | Channel 1, DQ1 config |
| Base + 0xA000 | CH1_CA | Channel 1, CA config |

(Note: Actual address decoding is implementation-specific in ddr_ahb_ic)

### 6.2 CSR Functional Groups

Each DQ slice CSR block contains:
- **TX Configuration**: Drive strength, slew rate, delay settings
- **RX Configuration**: Termination, VREF, delay settings
- **FIFO Control**: Pointers, thresholds, enables
- **Training Registers**: Training results, status
- **Debug/Observability**: Data capture, error counters

---

## 7. SECONDARY PHY MODE

When `SECONDARY_PHY = 1`:
- CMN block is not instantiated (shared from primary)
- MCU is not instantiated (primary MCU controls both)
- PLL is not instantiated (clocks received from i_pll_clk_* inputs)
- Only channel logic and DFI interface are active

This allows scalable multi-PHY systems where one primary PHY provides:
- PLL clocks to all PHYs
- MCU control to all PHYs via daisy-chained AHB
- VREF distribution to all PHYs

---

## 8. POWER MANAGEMENT

### 8.1 Clock Gating

Extensive clock gating throughout:
- Unused channels can be clock-gated
- DFI FIFOs clock-gated when empty
- MCU can be clock-gated when idle

### 8.2 Power Collapse Support

Signals for power domain shutdown:
- `i_ret_en`: Retention enable (state saved)
- `i_hs_en`: Headswitch enable (power off)

### 8.3 DFI Low-Power Modes

DFI protocol includes low-power handshaking:
- `dfi_lp_ctrl_req/ack`: Control plane low-power
- `dfi_lp_data_req/ack`: Data plane low-power
- Wakeup time specification via `dfi_lp_*_wakeup`

---

## 9. TEST AND DEBUG FEATURES

### 9.1 Scan Test

- Scan mode: `i_scan_mode`
- Scan chains for manufacturing test
- Frequency-dependent scan enables
- Scan clock and reset control

### 9.2 JTAG/Boundary Scan

- IEEE 1149.1 compliant TAP controller
- Boundary scan for board-level test
- Internal register access via JTAG

### 9.3 Loopback Modes

Direct `i_txrx_mode` enables internal loopback testing without external DRAM.

### 9.4 Debug Interface

- 32-bit `o_debug` bus for internal visibility
- Programmable debug mux via CSRs

---

## 10. DESIGN FOR TEST (DFT)

### 10.1 Scan Insertion

Design includes scan-ready constructs:
- Mux-D flip-flops
- Scan enable (`i_scan_en`)
- Test clock (`i_scan_clk`)

### 10.2 Memory BIST

ITCM and DTCM in MCU likely include built-in self-test (BIST) logic.

### 10.3 ATPG-Friendly Design

- Combinational loops avoided
- Reset initialization for all flops
- Controlled clock gating (scannable)

---

## Next Sections

This document provides the top-level architecture. The following sections will dive deeper into each major subsystem with line-by-line RTL analysis:

- **Section 11**: AHB Interconnect detailed analysis
- **Section 12**: CMN block detailed analysis
- **Section 13**: DFI block detailed analysis
- **Section 14**: MCU subsystem detailed analysis
- **Section 15**: Channel and DQ slice detailed analysis
- **Section 16**: PLL detailed analysis
- **Section 17**: Custom IP blocks analysis
- **Section 18**: Timing and constraints considerations

---

**Document Status**: Part 1 of comprehensive RTL analysis completed.
**Next**: Detailed subsystem analysis with code walkthroughs.
