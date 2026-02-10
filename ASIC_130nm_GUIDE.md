# Vortex to 130nm ASIC - Complete Implementation Guide 🔬

**Target Technology:** 130nm CMOS Process  
**Design Goal:** Custom ASIC implementation of Vortex GPGPU  
**Estimated Timeframe:** 6-12 months for full tapeout  
**Difficulty:** ⭐⭐⭐⭐⭐ Advanced (Requires ASIC design experience)

---

## 📋 Table of Contents

1. [Overview & Feasibility](#overview--feasibility)
2. [Technology Selection](#technology-selection)
3. [Design Modifications Required](#design-modifications-required)
4. [ASIC Design Flow](#asic-design-flow)
5. [Tool Requirements](#tool-requirements)
6. [Synthesis Strategy](#synthesis-strategy)
7. [Physical Design](#physical-design)
8. [Verification Strategy](#verification-strategy)
9. [Tape-Out Checklist](#tape-out-checklist)
10. [Expected Performance](#expected-performance)

---

## 🎯 Overview & Feasibility

### Why 130nm?

**Advantages:**
- ✅ **Mature process** - Well-characterized, fewer surprises
- ✅ **Lower cost** - ~$10K-50K for multi-project wafer (MPW)
- ✅ **Available through open-source** - SkyWater, MOSIS, etc.
- ✅ **Lower design complexity** - Fewer DFM rules
- ✅ **Educational access** - Universities can access via programs
- ✅ **Proven process** - Intel Pentium 4 era, stable

**Disadvantages:**
- ⚠️ **Lower density** - ~50K gates/mm²
- ⚠️ **Lower speed** - Fmax ~500 MHz (vs 3+ GHz in 7nm)
- ⚠️ **Higher power** - ~1 µW/MHz/gate
- ⚠️ **Larger die** - Vortex will be 20-50 mm²

### Feasibility Assessment

| Aspect | Feasibility | Notes |
|--------|-------------|-------|
| **Size** | ✅ Feasible | 2-4 cores fit in ~20mm² |
| **Frequency** | ✅ Feasible | Target 200-400 MHz |
| **Power** | ✅ Feasible | ~1-5W at 200MHz |
| **Cost** | ✅ Feasible | $10K-50K via MPW |
| **Complexity** | ⚠️ High | Requires ASIC expertise |
| **Timeframe** | ⚠️ Long | 6-12 months |

**Recommendation:** ✅ **FEASIBLE** for experienced ASIC team or university project

---

## 🏭 Technology Selection

### Option 1: SkyWater SKY130 (Recommended for Open-Source)

**Provider:** SkyWater Technology + Google  
**Node:** 130nm (SKY130)  
**Status:** Open-source PDK, free access

**Specifications:**
- **Gate density:** ~50K gates/mm²
- **Standard cells:** Multiple libraries (HD, HS, LP)
- **Voltage:** 1.8V (core), 3.3V (I/O)
- **Metal layers:** 5 layers
- **Fmax:** ~500 MHz (fast corners)
- **Access:** Free PDK, MPW runs via Google/Efabless

**Advantages:**
- ✅ **Free PDK** - No license costs
- ✅ **Open-source** - Full visibility
- ✅ **Community support** - Active community
- ✅ **MPW programs** - Regular shuttle runs (Efabless)
- ✅ **Tools available** - Works with OpenLane, Cadence, Synopsys

**Disadvantages:**
- ⚠️ Limited documentation vs commercial PDKs
- ⚠️ Smaller design community
- ⚠️ Fewer IP blocks available

**Cost:**
- **PDK:** Free
- **Tools:** $0 (open-source) or $50K+ (commercial)
- **Tapeout:** $300 (tiny), $10K (small), $50K (medium)

**Website:** https://skywater-pdk.readthedocs.io/

### Option 2: Commercial 130nm (e.g., TSMC, UMC, SMIC)

**Providers:** TSMC CL013G, UMC L130, SMIC 0.13µm  
**Status:** Commercial, requires NDA

**Specifications:**
- **Gate density:** ~80K gates/mm² (optimized)
- **Standard cells:** Mature libraries
- **Voltage:** 1.2V (core), 2.5V/3.3V (I/O)
- **Metal layers:** 6-8 layers
- **Fmax:** ~600-800 MHz (fast corners)
- **Access:** Via foundry or MPW aggregator (MOSIS, Europractice)

**Advantages:**
- ✅ **Mature process** - Well-characterized
- ✅ **Better density** - ~60% better than SkyWater
- ✅ **Higher performance** - ~20-30% faster
- ✅ **More IP** - Memory compilers, I/O libraries

**Disadvantages:**
- ⚠️ **Expensive PDK** - $100K+ license
- ⚠️ **NDA required** - Closed-source
- ⚠️ **Tool costs** - Must use commercial EDA tools

**Cost:**
- **PDK:** $100K+ (or via university program)
- **Tools:** $200K+ per seat (Cadence/Synopsys)
- **Tapeout:** $50K-150K (full mask set)

### Option 3: University Access (MOSIS, Europractice)

**Programs:** MOSIS MEP, Europractice EUROPRACTICE  
**Technologies:** Various 130nm (TSMC, ON Semi, etc.)

**Advantages:**
- ✅ **Subsidized for universities** - Reduced costs
- ✅ **Multiple foundry options**
- ✅ **Educational support**

**Costs:**
- **MPW run:** $5K-20K (per mm²)
- **Tools:** Often available through university

**Website:** 
- MOSIS: https://www.mosis.com/
- Europractice: https://europractice-ic.com/

### Recommendation

| Use Case | Recommended Option |
|----------|-------------------|
| **Open-source / Research** | SkyWater SKY130 + OpenLane |
| **University Project** | MOSIS/Europractice MPW |
| **Commercial Product** | TSMC/UMC with Synopsys/Cadence |
| **Learning / Prototyping** | SkyWater SKY130 + OpenLane |

**Our Choice for This Guide:** **SkyWater SKY130** (open-source, accessible)

---

## 🔧 Design Modifications Required

### 1. RTL Modifications

#### Remove FPGA-Specific Constructs

**Current Issues:**
```systemverilog
// FPGA block RAM inference
(* ram_style = "block" *)
reg [31:0] memory [0:1023];

// FPGA DSP inference
(* use_dsp = "yes" *)
wire [31:0] product = a * b;

// FPGA-specific primitives
BRAM_TDP_MACRO #(...) bram_inst (...);
```

**ASIC-Friendly Alternatives:**
```systemverilog
// Standard memory (will be replaced by compiler)
reg [31:0] memory [0:1023];

// Standard multiplier
wire [31:0] product = a * b;

// Use generic inference, not primitives
```

**Files to Modify:**
- `hw/rtl/cache/VX_cache_data.sv` - Remove RAM inference attributes
- `hw/rtl/core/VX_alu_muldiv.sv` - Remove DSP attributes
- `hw/rtl/mem/` - Replace FPGA memory controllers

#### Add Scan Chain for DFT

**Required for ASIC testing:**
```systemverilog
module VX_core (
    // Existing ports...
    
    // DFT ports
    input  wire scan_mode,      // Scan chain mode
    input  wire scan_enable,    // Scan enable
    input  wire scan_in,        // Scan input
    output wire scan_out        // Scan output
);
```

**Files to Modify:**
- All sequential modules need scan chain insertion
- Top-level modules need DFT ports
- Use commercial DFT tools (or OpenLane DFT flow)

#### Replace Vendor IP

**Current IP to Replace:**
| Current IP | Replacement |
|-----------|-------------|
| **FPGA Block RAM** | SRAM compiler (memory compiler) |
| **FPGA DSP** | Standard RTL multipliers |
| **Clock managers (PLL/MMCM)** | ASIC PLL/DLL IP |
| **I/O buffers** | ASIC I/O pad library |

#### Optimize for ASIC

**Key Changes:**
```systemverilog
// FPGA: Distributed RAM (LUTs)
// ASIC: Use standard cells or SRAM

// FPGA: Pipeline everything (lots of registers)
// ASIC: Balance pipeline depth (area vs speed)

// FPGA: Use block RAM for small memories
// ASIC: Use register files for small memories (<1KB)
```

### 2. Memory Architecture Changes

#### On-Chip Memory (SRAM)

**FPGA Implementation:**
- Block RAM: 16KB L1 I-Cache, 16KB L1 D-Cache
- Total: ~32KB per core × N cores

**ASIC Implementation (SkyWater):**
- Use SRAM compiler (OpenRAM)
- Multiple SRAM banks for parallelism
- Example: 8 banks × 4KB = 32KB per cache

**OpenRAM Configuration:**
```python
# Example OpenRAM configuration
word_size = 32        # 32-bit words
num_words = 1024      # 1K words = 4KB
num_banks = 1
tech_name = "sky130"
output_name = "sram_32x1024"
output_path = "./sram"
```

**Integration:**
```systemverilog
// Use compiled SRAM
sram_32x1024 icache_ram_bank0 (
    .clk(clk),
    .csb(~chip_select),
    .web(~write_enable),
    .addr(address),
    .din(write_data),
    .dout(read_data)
);
```

#### Register File Sizing

**Original Vortex:**
- 32 threads × 32 registers × 32 bits = 32Kb per warp
- Multiple warps → Large register file

**130nm Optimization:**
- Consider reducing threads/warp (4-8 instead of 32)
- Use fewer warps per core
- Trade throughput for area

**Recommended Configuration:**
```
NUM_CORES       = 2-4      # Start small
NUM_WARPS       = 4        # Fewer warps
NUM_THREADS     = 4-8      # Fewer threads
L1_CACHE_SIZE   = 8-16 KB  # Smaller caches
L2_CACHE_SIZE   = 32 KB    # Shared L2
L3_CACHE        = Disable  # Save area
```

### 3. Clock and Reset Architecture

#### Clock Tree

**FPGA:**
- Global clock buffers (BUFG)
- Automatic clock distribution

**ASIC:**
- Clock tree synthesis (CTS) required
- Multiple clock domains need gating
- Clock gating for power reduction

**Modifications:**
```systemverilog
// Add clock gating
wire gated_clk;
ICG_CLK_GATE clock_gate (
    .CK(clk),
    .E(enable),
    .CKG(gated_clk)
);

// Use gated clock for non-critical logic
always_ff @(posedge gated_clk or negedge rst_n) begin
    // Sequential logic
end
```

#### Reset Strategy

**Asynchronous Reset Synchronizer:**
```systemverilog
// Reset synchronizer for ASIC
reg [2:0] rst_sync;
always_ff @(posedge clk or negedge por_n) begin
    if (!por_n) begin
        rst_sync <= 3'b000;
    end else begin
        rst_sync <= {rst_sync[1:0], 1'b1};
    end
end
assign rst_n = rst_sync[2];
```

### 4. I/O and Pad Ring

**Required I/O:**
- Clock input (PLL reference)
- Reset input
- JTAG/Debug interface (4-5 pins)
- Memory interface (AXI/Wishbone) - 50-100 pins
- Power/Ground - Multiple pins

**Pad Ring Components:**
```
Pad Ring:
    ├── Power pads (VDD, VSS)
    ├── I/O pads (LVDS or CMOS)
    ├── Corner cells (4 corners)
    └── Core area (digital logic)
```

**Example I/O Count:**
- Clock: 1 pin
- Reset: 1 pin
- JTAG: 5 pins (TCK, TMS, TDI, TDO, TRST)
- AXI4: ~80 pins (addr, data, control)
- Power: 20-40 pins (distributed)
- **Total:** ~110-130 pins

**Package:** QFP144 or BGA (sufficient for 130 pins)

---

## 🔄 ASIC Design Flow

### Overview

```
┌─────────────────┐
│  1. RTL Design  │  ← (Vortex RTL, modified for ASIC)
└────────┬────────┘
         │
┌────────▼────────┐
│  2. Synthesis   │  ← (Yosys or Synopsys DC)
└────────┬────────┘
         │
┌────────▼────────┐
│  3. Floorplan   │  ← (OpenLane or Cadence Innovus)
└────────┬────────┘
         │
┌────────▼────────┐
│  4. Placement   │  ← (Place standard cells)
└────────┬────────┘
         │
┌────────▼────────┐
│  5. CTS         │  ← (Clock tree synthesis)
└────────┬────────┘
         │
┌────────▼────────┐
│  6. Routing     │  ← (Metal routing)
└────────┬────────┘
         │
┌────────▼────────┐
│  7. Timing/DRC  │  ← (Verification)
└────────┬────────┘
         │
┌────────▼────────┐
│  8. GDSII       │  ← (Final layout for foundry)
└─────────────────┘
```

### Detailed Flow

#### Stage 1: RTL Preparation (2-4 weeks)

**Tasks:**
1. Remove FPGA-specific code
2. Add DFT logic (scan chains)
3. Add clock gating
4. Optimize for ASIC (reduce area)
5. Lint and synthesize with target library

**Tools:**
- Verilator: Lint checking
- Yosys: Initial synthesis test
- Synopsys Design Compiler: Final synthesis (if available)

**Deliverables:**
- ASIC-ready RTL
- Synthesis constraints (SDC file)
- Configuration for target size

#### Stage 2: Synthesis (1-2 weeks)

**Objective:** Convert RTL to gate-level netlist

**Tool Options:**

**Option A: Yosys (Open-Source)**
```bash
# Install Yosys with SkyWater support
git clone https://github.com/YosysHQ/yosys.git
cd yosys
make install

# Synthesis script
yosys -p "
    read_verilog -sv hw/rtl/**/*.sv;
    hierarchy -top Vortex;
    synth -top Vortex;
    dfflibmap -liberty sky130_fd_sc_hd__tt_025C_1v80.lib;
    abc -liberty sky130_fd_sc_hd__tt_025C_1v80.lib;
    clean;
    write_verilog vortex_netlist.v;
"
```

**Option B: Synopsys Design Compiler (Commercial)**
```tcl
# DC synthesis script
read_verilog hw/rtl/**/*.sv
elaborate Vortex
link
uniquify
check_design

# Constraints
create_clock -period 5.0 [get_ports clk]  # 200 MHz
set_input_delay 0.5 -clock clk [all_inputs]
set_output_delay 0.5 -clock clk [all_outputs]
set_max_area 0  # Optimize for area

# Compile
compile_ultra
report_area
report_timing
write -f verilog -out vortex_netlist.v
```

**Synthesis Constraints (SDC file):**
```tcl
# vortex.sdc
create_clock -name clk -period 5.0 [get_ports clk]
set_clock_uncertainty 0.2 [get_clocks clk]
set_input_delay 0.5 -clock clk [all_inputs]
set_output_delay 0.5 -clock clk [all_outputs]
set_load 0.01 [all_outputs]
set_driving_cell -lib_cell sky130_fd_sc_hd__buf_1 [all_inputs]
```

**Expected Results:**
- Gate count: 500K - 2M gates (depending on config)
- Area: 10-50 mm² in 130nm
- Fmax: 200-400 MHz (post-synthesis estimate)

#### Stage 3: Floorplanning (1-2 weeks)

**Objective:** Define chip layout and block placement

**Tool Options:**

**Option A: OpenLane (Open-Source)**
```python
# config.json for OpenLane
{
    "DESIGN_NAME": "Vortex",
    "VERILOG_FILES": ["vortex_netlist.v"],
    "CLOCK_PERIOD": 5.0,
    "CLOCK_PORT": "clk",
    "DIE_AREA": "0 0 5000 5000",  # 5mm x 5mm
    "FP_CORE_UTIL": 40,            # 40% utilization
    "FP_PDN_VPITCH": 100,
    "FP_PDN_HPITCH": 100,
    "PL_TARGET_DENSITY": 0.45
}
```

**Option B: Cadence Innovus (Commercial)**
```tcl
# Innovus floorplan script
floorPlan -site core -r 1.0 0.7 5 5 5 5
addRing -nets {VDD VSS} -width 5 -spacing 1
addStripe -nets {VDD VSS} -layer metal4 -width 2
```

**Floorplan Considerations:**
- **Core utilization:** 40-60% (leave room for routing)
- **Aspect ratio:** ~1:1 (square die) or 1:1.5
- **Power grid:** Multiple VDD/VSS rings and stripes
- **I/O placement:** Pads around perimeter
- **Macro placement:** SRAMs in organized banks

**Example Floorplan (2-core Vortex):**
```
┌─────────────────────────────────────┐
│  Pad Ring (I/O pads)                │
│  ┌───────────────────────────────┐  │
│  │ Core Area                     │  │
│  │  ┌──────────┐  ┌──────────┐  │  │
│  │  │  Core 0  │  │  Core 1  │  │  │
│  │  │  + L1    │  │  + L1    │  │  │
│  │  └──────────┘  └──────────┘  │  │
│  │  ┌─────────────────────────┐ │  │
│  │  │       L2 Cache          │ │  │
│  │  └─────────────────────────┘ │  │
│  │  ┌─────────────────────────┐ │  │
│  │  │    Memory Controller    │ │  │
│  │  └─────────────────────────┘ │  │
│  └───────────────────────────────┘  │
│  Power pads (VDD/VSS)               │
└─────────────────────────────────────┘
Die size: ~5mm × 5mm = 25mm²
```

#### Stage 4: Placement (1-2 weeks)

**Objective:** Place all standard cells

**OpenLane:**
```bash
# Run placement
run_placement
```

**Innovus:**
```tcl
# Placement
setPlaceMode -place_global_place_io_pins true
placeDesign -prePlaceOpt
refinePlace
```

**Placement Optimization:**
- Minimize wire length
- Balance timing across paths
- Respect floorplan constraints
- Avoid congestion

#### Stage 5: Clock Tree Synthesis (1 week)

**Objective:** Build clock distribution network

**OpenLane:**
```bash
run_cts
```

**Innovus:**
```tcl
# CTS
create_ccopt_clock_tree_spec
ccopt_design
```

**Clock Tree Metrics:**
- Skew: < 100 ps target
- Insertion delay: ~ 1-2 ns
- Buffers: ~1000-5000 (depending on size)

#### Stage 6: Routing (2-3 weeks)

**Objective:** Route all signal nets

**OpenLane:**
```bash
run_routing
```

**Innovus:**
```tcl
# Routing
setNanoRouteMode -routeWithTimingDriven true
routeDesign
```

**Routing Challenges:**
- **Congestion:** Dense areas need more metal layers
- **Timing closure:** May need buffer insertion
- **DRC violations:** Spacing, width, via rules

**Metal Stack (SkyWater SKY130):**
- Metal 1: Local routing
- Metal 2: Local routing
- Metal 3: Intermediate routing
- Metal 4: Power stripes, long routes
- Metal 5: Power grid, global routes

#### Stage 7: Signoff (2-4 weeks)

**Verification Steps:**

**1. Static Timing Analysis (STA)**
```bash
# OpenSTA (open-source)
sta
read_liberty sky130_fd_sc_hd__tt_025C_1v80.lib
read_verilog vortex_netlist.v
link_design Vortex
read_sdc vortex.sdc
read_spef vortex.spef
report_checks -path_delay min_max
```

**Checks:**
- Setup time violations: 0 target
- Hold time violations: 0 (must be 0)
- Max frequency: > 200 MHz target

**2. Design Rule Check (DRC)**
```bash
# Magic DRC (open-source)
magic -T sky130A.tech vortex.gds
drc check
drc count
```

**Checks:**
- Metal spacing violations: 0
- Via violations: 0
- Density violations: 0

**3. Layout vs. Schematic (LVS)**
```bash
# Netgen LVS (open-source)
netgen -batch lvs "vortex.gds Vortex" "vortex_netlist.sp Vortex" sky130A.tech
```

**Checks:**
- Netlist match: 100%
- Pin match: 100%
- Device match: 100%

**4. Power Analysis**
```bash
# Using Innovus or PrimeTime PX
read_power_intent -cpf vortex.cpf
analyze_power
```

**Targets:**
- Dynamic power: < 5W @ 200 MHz
- Leakage power: < 500 mW
- Peak power: < 10W

**5. Formal Verification**
```bash
# Synopsys Formality
read_verilog -r vortex_rtl.v
read_verilog -i vortex_netlist.v
match
verify
```

**Check:** RTL == Netlist (100% match)

#### Stage 8: GDSII Generation (1 week)

**Final Layout Export:**
```bash
# OpenLane final export
run_magic
run_magic_spice_export
run_klayout

# Output: vortex.gds (GDSII layout file)
```

**Deliverables to Foundry:**
- **vortex.gds** - Layout (GDSII format)
- **vortex.netlist.sp** - Netlist (SPICE format)
- **vortex.sdc** - Timing constraints
- **Design datasheet** - Specifications
- **Test plan** - How to test the chip

---

## 🛠️ Tool Requirements

### Option 1: Open-Source Flow (Low Cost)

**Tools:**
| Tool | Purpose | License |
|------|---------|---------|
| **Yosys** | Synthesis | ISC (free) |
| **OpenLane** | Full ASIC flow | Apache 2.0 (free) |
| **Magic** | Layout viewer, DRC | MIT (free) |
| **Netgen** | LVS verification | GPL (free) |
| **OpenSTA** | Timing analysis | BSD (free) |
| **KLayout** | Layout viewer/editor | GPL (free) |
| **OpenRAM** | SRAM compiler | BSD (free) |
| **Verilator** | RTL simulation | GPL (free) |

**Total Cost:** $0 (software) + $300-10K (tapeout via Efabless)

**Installation:**
```bash
# OpenLane setup (includes most tools)
git clone https://github.com/The-OpenROAD-Project/OpenLane.git
cd OpenLane
make

# Or use Docker
docker pull efabless/openlane
```

**Advantages:**
- ✅ Zero software cost
- ✅ Full control and visibility
- ✅ Active community support
- ✅ Continuous improvement

**Disadvantages:**
- ⚠️ Less mature than commercial tools
- ⚠️ Fewer advanced features
- ⚠️ Limited vendor support
- ⚠️ Longer iteration time

### Option 2: Commercial Flow (High Performance)

**Tools:**
| Tool | Purpose | Cost |
|------|---------|------|
| **Synopsys Design Compiler** | Synthesis | $200K+/seat |
| **Cadence Innovus** | Place & Route | $200K+/seat |
| **Mentor Calibre** | DRC/LVS | $150K+/seat |
| **Synopsys PrimeTime** | STA | $150K+/seat |
| **Cadence Voltus** | Power analysis | $150K+/seat |
| **Synopsys Formality** | Equivalence check | $100K+/seat |

**Total Cost:** ~$1M+ for full suite (or via university program)

**Advantages:**
- ✅ Industry-standard
- ✅ Mature, robust
- ✅ Better optimization
- ✅ Vendor support
- ✅ Advanced features

**Disadvantages:**
- ⚠️ Expensive
- ⚠️ Requires NDA
- ⚠️ Steep learning curve
- ⚠️ Limited to licensed users

### Option 3: Hybrid Flow (Recommended)

**Approach:** Use open-source where possible, commercial where necessary

| Stage | Tool | Cost |
|-------|------|------|
| **RTL dev** | Verilator | Free |
| **Synthesis** | Yosys or DC | Free or $200K |
| **P&R** | OpenLane or Innovus | Free or $200K |
| **DRC/LVS** | Magic or Calibre | Free or $150K |
| **STA** | OpenSTA or PrimeTime | Free or $150K |
| **Tapeout** | Efabless or MOSIS | $300-50K |

**Recommendation for University:** Use open-source + university tool access

---

## 📐 Synthesis Strategy

### Configuration for 130nm

**Recommended Starting Configuration:**
```systemverilog
// hw/rtl/VX_config.vh (ASIC version)

// Architecture
`define NUM_CLUSTERS    1      // Single cluster
`define NUM_CORES       2      // 2 cores (manageable size)
`define NUM_WARPS       4      // 4 warps per core
`define NUM_THREADS     4      // 4 threads per warp

// Issue width
`define ISSUE_WIDTH     1      // Single issue (save area)

// Execution units
`define NUM_ALU_BLOCKS  2      // 2 ALUs per core
`define NUM_FPU_BLOCKS  1      // 1 FPU per core
`define NUM_LSU_BLOCKS  1      // 1 LSU per core
`define NUM_SFU_BLOCKS  1      // 1 SFU per core

// Caches
`define L1_ICACHE_SIZE  8192   // 8 KB I-cache
`define L1_DCACHE_SIZE  8192   // 8 KB D-cache
`define L2_CACHE_SIZE   32768  // 32 KB L2
// Disable L3 for area savings

// Memory
`define LMEM_SIZE       4096   // 4 KB local memory per core
```

**Expected Statistics:**
- **Gate count:** ~800K gates (2 cores)
- **Area:** ~16-20 mm² (in 130nm)
- **Power:** ~2-3W @ 200 MHz
- **Frequency:** 200-300 MHz (target)

### Synthesis Scripts

**Yosys Script (vortex_synth.ys):**
```tcl
# Read design
read_verilog -sv hw/rtl/VX_define.vh
read_verilog -sv hw/rtl/VX_config.vh
read_verilog -sv hw/rtl/VX_gpu_pkg.sv
read_verilog -sv hw/rtl/**/*.sv

# Elaborate
hierarchy -top Vortex
hierarchy -check

# Synthesis
synth -top Vortex

# Technology mapping
dfflibmap -liberty sky130_fd_sc_hd__tt_025C_1v80.lib
abc -liberty sky130_fd_sc_hd__tt_025C_1v80.lib -script "+strash;ifraig;scorr;dc2;dretime;retime,-D,{D},-M,6;strash;dch,-f;map,-M,1,{D}"

# Clean and optimize
clean -purge
opt_clean

# Reports
stat -liberty sky130_fd_sc_hd__tt_025C_1v80.lib
tee -o synth_report.txt stat

# Output
write_verilog -noattr vortex_netlist.v
write_json vortex.json
```

**Run Synthesis:**
```bash
yosys vortex_synth.ys | tee synth.log
```

### Area Optimization Techniques

**1. Reduce Parallelism:**
```systemverilog
// Instead of 4 ALUs:
`define NUM_ALU_BLOCKS 2  // Half the ALUs

// Instead of 16 warps:
`define NUM_WARPS 4       // Fewer warps
```

**2. Share Resources:**
```systemverilog
// Share FPU across multiple pipeline stages
// Use multiplexing instead of replication
```

**3. Simplify Cache:**
```systemverilog
// Reduce associativity
`define L1_NUM_WAYS 2     // 2-way instead of 4-way

// Smaller caches
`define L1_CACHE_SIZE 4096  // 4KB instead of 16KB
```

**4. Register File Optimization:**
```systemverilog
// Use SRAM for register file if > 256 entries
// Otherwise, use standard cells
```

**5. Clock Gating:**
```systemverilog
// Gate clocks when units idle
wire alu_enable = valid && (opcode == ALU_OP);
ICG_CELL alu_gate (.CK(clk), .E(alu_enable), .CKG(alu_clk));
```

---

## 🏗️ Physical Design

### Die Size Estimation

**Gate Density (130nm):**
- SkyWater SKY130: ~50K gates/mm²
- Commercial 130nm: ~80K gates/mm²

**Vortex Configuration:**
| Config | Gates | Area (SKY130) | Area (Commercial) |
|--------|-------|---------------|-------------------|
| 1 core, minimal | 400K | 8 mm² | 5 mm² |
| 2 cores, small | 800K | 16 mm² | 10 mm² |
| 4 cores, medium | 1.6M | 32 mm² | 20 mm² |
| 8 cores, large | 3.2M | 64 mm² | 40 mm² |

**Recommendation:** Start with **2 cores** (~16 mm²)

### Floorplan Strategy

**Block-Level Organization:**
```
Core 0:
    ├── Pipeline stages (60% of core area)
    ├── Register file (25% of core area)
    ├── L1 I-cache (8% of core area)
    └── L1 D-cache (7% of core area)

Shared:
    ├── L2 cache (30% of total area)
    ├── Memory controller (10% of total area)
    └── Control logic (5% of total area)
```

**Physical Hierarchy:**
```
Top (Vortex)
    ├── Core[0]
    │   ├── Pipeline
    │   ├── RegFile
    │   ├── L1_ICache
    │   └── L1_DCache
    ├── Core[1]
    │   ├── Pipeline
    │   ├── RegFile
    │   ├── L1_ICache
    │   └── L1_DCache
    ├── L2Cache
    ├── MemoryController
    └── PadRing
```

### Power Grid Design

**Power Strategy:**
```
VDD/VSS Distribution:
    ├── Pad ring (primary power)
    ├── Power rings (around core)
    ├── Power stripes (vertical & horizontal)
    └── Power rails (standard cell rows)
```

**Power Grid Parameters:**
- **Ring width:** 5-10 µm
- **Stripe width:** 2-5 µm
- **Stripe spacing:** 50-100 µm
- **IR drop target:** < 50 mV

### Clock Distribution

**Clock Tree:**
```
PLL (External clock in)
    ├── Clock buffer tree
    │   ├── Core0 clock
    │   │   ├── Pipeline clocks
    │   │   └── Cache clocks
    │   ├── Core1 clock
    │   │   ├── Pipeline clocks
    │   │   └── Cache clocks
    │   └── L2 clock
```

**Clock Specs:**
- **Skew target:** < 100 ps
- **Jitter target:** < 50 ps
- **Insertion delay:** ~1-2 ns

---

## ✅ Verification Strategy

### Pre-Silicon Verification

**1. RTL Simulation**
```bash
# Run all tests on modified RTL
cd build
make -s -C sim/rtlsim
./ci/regression.sh --driver=rtlsim
```

**2. Gate-Level Simulation (GLS)**
```bash
# Simulate post-synthesis netlist
verilator --cc vortex_netlist.v \
    --exe testbench.cpp \
    --timing \
    -LDFLAGS "-lelf" \
    --trace
```

**3. Formal Verification**
```bash
# Equivalence checking
formality
read_verilog -r hw/rtl/**/*.sv  # RTL
read_verilog -i vortex_netlist.v  # Netlist
match
verify
```

**4. Power Analysis**
```bash
# VCD-based power analysis
vcd2saif -input sim.vcd -output sim.saif
primetime_px
read_saif sim.saif
report_power
```

### Post-Silicon Verification Plan

**1. Scan Chain Test**
```
Objective: Verify all flip-flops
Method: Shift patterns through scan chain
Coverage: 100% of sequential elements
```

**2. JTAG/Debug Test**
```
Objective: Verify debug interface
Method: Read/write registers via JTAG
Coverage: All debug registers
```

**3. Memory Test**
```
Objective: Verify SRAM functionality
Method: Write/read patterns to all caches
Coverage: All memory addresses
```

**4. Functional Test**
```
Objective: Run real programs
Method: Load simple programs, verify output
Tests:
    - vecadd (simple)
    - saxpy (moderate)
    - sgemm (complex)
```

**5. Performance Test**
```
Objective: Measure frequency and power
Method: Run benchmarks, measure with oscilloscope
Metrics:
    - Max frequency (MHz)
    - Power consumption (W)
    - Performance (GFlops)
```

**6. Temperature Stress Test**
```
Objective: Verify reliability
Method: Run at various temperatures (-40°C to 125°C)
Coverage: Full temperature range
```

---

## 📋 Tape-Out Checklist

### Design Readiness

- [ ] **RTL frozen** - No more design changes
- [ ] **All testbenches pass** - 100% pass rate
- [ ] **Synthesis clean** - No errors/warnings
- [ ] **Timing closed** - All paths meet timing
- [ ] **DRC clean** - Zero violations
- [ ] **LVS clean** - 100% match
- [ ] **Power analysis done** - Within budget
- [ ] **Formal verification** - RTL == Netlist
- [ ] **Documentation complete** - Datasheet, test plan

### Deliverables

- [ ] **GDSII file** - Final layout (vortex.gds)
- [ ] **Netlist** - SPICE netlist (vortex.sp)
- [ ] **LEF file** - Abstract view (vortex.lef)
- [ ] **Timing library** - Liberty file (.lib)
- [ ] **Design datasheet** - Specifications
- [ ] **Test plan** - Post-silicon test strategy
- [ ] **Assembly drawing** - Package info

### Foundry Submission

- [ ] **Foundry selected** - SkyWater, MOSIS, etc.
- [ ] **Design rules checked** - Foundry-specific DRC
- [ ] **NDA signed** - If commercial foundry
- [ ] **Payment arranged** - MPW fee paid
- [ ] **Submission deadline** - MPW shuttle date
- [ ] **Files uploaded** - Via foundry portal
- [ ] **Confirmation received** - From foundry

---

## 🚀 Expected Performance (130nm ASIC)

### Frequency Targets

| Corner | Temperature | Voltage | Fmax |
|--------|-------------|---------|------|
| **Fast** | -40°C | 2.0V | 400 MHz |
| **Typical** | 25°C | 1.8V | 300 MHz |
| **Slow** | 125°C | 1.6V | 200 MHz |

**Target Operating Point:** 200-250 MHz @ 1.8V, 25°C

### Performance Estimates

**Configuration: 2 cores, 4 warps/core, 4 threads/warp**

| Metric | Value | Notes |
|--------|-------|-------|
| **Frequency** | 200 MHz | Conservative target |
| **Cores** | 2 | Fits in ~16 mm² |
| **Threads** | 32 (total) | 4 warps × 4 threads × 2 cores |
| **Peak INT** | 400 MIPS | 2 cores × 200 MHz |
| **Peak FP32** | 400 MFlops | 1 FPU/core × 200 MHz × 2 |
| **Memory BW** | ~3.2 GB/s | 128-bit @ 200 MHz |
| **Power** | 2-3W | Dynamic + leakage |
| **Energy Eff** | ~130 MFlops/W | At 200 MHz |

### Comparison Table

| Design | Process | Freq | Cores | Performance | Power | Area |
|--------|---------|------|-------|-------------|-------|------|
| **Vortex ASIC** | 130nm | 200 MHz | 2 | 0.4 GFlops | 2-3W | 16 mm² |
| **Vortex FPGA** | Stratix 10 | 200 MHz | 32 | 25.6 GFlops | 6W | N/A |
| **ARM Mali-400** | 40nm | 250 MHz | 4 | ~10 GFlops | 1W | 5 mm² |
| **NVIDIA V100** | 12nm | 1400 MHz | 5120 | 15 TFlops | 300W | 815 mm² |

**Note:** Vortex 130nm is **research/educational**; commercial GPUs are 10-100x more advanced.

### Performance Scaling

**If scaled to advanced node (e.g., 28nm):**
- Frequency: 200 MHz → 1 GHz (5x)
- Area: 16 mm² → 1.6 mm² (10x smaller)
- Power: 2W → 0.5W (4x better)
- Performance: 0.4 GFlops → 2 GFlops (5x)

**If scaled to 7nm FinFET:**
- Frequency: 200 MHz → 2-3 GHz (10-15x)
- Area: 16 mm² → 0.1 mm² (160x smaller)
- Power: 2W → 0.2W (10x better)
- Performance: 0.4 GFlops → 4-6 GFlops (10-15x)

---

## 💰 Cost Breakdown

### SkyWater SKY130 (Open-Source)

| Item | Cost | Notes |
|------|------|-------|
| **PDK License** | $0 | Free |
| **EDA Tools** | $0 | OpenLane (open-source) |
| **Tapeout (Tiny)** | $300 | 1mm × 1mm via Efabless |
| **Tapeout (Small)** | $10,000 | 5mm × 5mm via Efabless |
| **Tapeout (Medium)** | $50,000 | 10mm × 10mm (full MPW) |
| **Packaging** | $500-5K | Depends on package type |
| **Testing** | $1K-10K | Post-silicon validation |
| **Total (Small)** | **$12K-25K** | 2-core Vortex (~5mm × 5mm) |

### Commercial 130nm (TSMC/UMC)

| Item | Cost | Notes |
|------|------|-------|
| **PDK License** | $100K+ | Or via university |
| **EDA Tools** | $500K+ | Synopsys/Cadence suite |
| **Tapeout (MPW)** | $50K | Via MOSIS/Europractice |
| **Tapeout (Full)** | $200K+ | Full reticle |
| **Packaging** | $5K-20K | Depends on volume |
| **Testing** | $10K-50K | Comprehensive testing |
| **Total (MPW)** | **$665K+** | With commercial tools |
| **Total (University)** | **$65K-100K** | With university access |

### Recommendations by Budget

| Budget | Path | Expected Outcome |
|--------|------|------------------|
| **$15-30K** | SkyWater + OpenLane | Functional chip, educational/research |
| **$50-100K** | University program + commercial tools | Production-quality chip |
| **$500K+** | Commercial foundry + full tools | High-performance chip |

---

## 🎓 Step-by-Step Implementation Plan

### Phase 1: Preparation (Month 1-2)

**Week 1-2: RTL Modifications**
- [ ] Remove FPGA-specific code
- [ ] Add clock gating logic
- [ ] Configure for ASIC (2 cores, small caches)
- [ ] Verify with RTL simulation

**Week 3-4: Tool Setup**
- [ ] Install OpenLane
- [ ] Install SkyWater PDK
- [ ] Set up design environment
- [ ] Run test designs

**Week 5-6: Memory Compiler**
- [ ] Install OpenRAM
- [ ] Generate SRAM macros (8KB caches)
- [ ] Integrate SRAMs into design
- [ ] Verify SRAM functionality

**Week 7-8: Initial Synthesis**
- [ ] Synthesize with Yosys
- [ ] Analyze area and timing
- [ ] Optimize configuration
- [ ] Iterate until area < 20 mm²

**Deliverable:** ASIC-ready RTL + synthesis passing

### Phase 2: Physical Design (Month 3-5)

**Week 9-12: Floorplanning**
- [ ] Run OpenLane floorplan
- [ ] Define power grid
- [ ] Place SRAM macros
- [ ] Optimize utilization

**Week 13-16: Placement & Routing**
- [ ] Run placement
- [ ] Run clock tree synthesis
- [ ] Run routing
- [ ] Fix DRC violations

**Week 17-20: Timing Closure**
- [ ] Run STA (OpenSTA)
- [ ] Fix timing violations
- [ ] Optimize critical paths
- [ ] Verify all corners

**Deliverable:** Routed design passing timing

### Phase 3: Verification (Month 5-6)

**Week 21-22: DRC/LVS**
- [ ] Run Magic DRC
- [ ] Run Netgen LVS
- [ ] Fix all violations
- [ ] Get clean reports

**Week 23-24: Final Verification**
- [ ] Gate-level simulation
- [ ] Power analysis
- [ ] Formal verification
- [ ] Generate final GDSII

**Deliverable:** Tape-out ready GDSII

### Phase 4: Tape-Out (Month 6)

**Week 25: Pre-Submission**
- [ ] Final design review
- [ ] Prepare documentation
- [ ] Check all deliverables
- [ ] Submit to Efabless

**Week 26-36: Fabrication**
- Wait for fabrication (~10-12 weeks)
- Monitor shuttle progress
- Prepare test setup

**Deliverable:** Fabricated chips

### Phase 5: Post-Silicon (Month 9-12)

**Week 37-40: Bring-Up**
- [ ] Receive chips
- [ ] Power-on test
- [ ] JTAG test
- [ ] Scan chain test

**Week 41-44: Functional Test**
- [ ] Load simple programs
- [ ] Run vecadd test
- [ ] Run saxpy test
- [ ] Verify results

**Week 45-48: Characterization**
- [ ] Frequency testing
- [ ] Power measurement
- [ ] Performance benchmarks
- [ ] Write up results

**Deliverable:** Working silicon + characterization report

---

## 📚 Resources & References

### Documentation

1. **SkyWater PDK:** https://skywater-pdk.readthedocs.io/
2. **OpenLane:** https://github.com/The-OpenROAD-Project/OpenLane
3. **OpenRAM:** https://github.com/VLSIDA/OpenRAM
4. **Efabless:** https://efabless.com/
5. **MOSIS:** https://www.mosis.com/

### Tutorials

1. **Zero to ASIC Course:** https://zerotoasiccourse.com/
2. **OpenLane Tutorial:** https://openlane.readthedocs.io/
3. **SkyWater Tutorial:** https://skywater-pdk.readthedocs.io/en/main/getting-started.html

### Community

1. **OpenLane Slack:** openlane.slack.com
2. **SkyWater PDK Slack:** skywater-pdk.slack.com
3. **Efabless Forum:** https://forum.efabless.com/

### Books

1. **"CMOS VLSI Design"** by Weste & Harris
2. **"Digital Integrated Circuits"** by Rabaey
3. **"ASIC Design in the Silicon Sandbox"** by Hollis

---

## 🎯 Summary & Next Steps

### Key Takeaways

1. ✅ **Feasible:** Vortex can be implemented in 130nm
2. ✅ **Affordable:** $15K-30K via open-source flow
3. ✅ **Achievable:** 6-12 months with ASIC experience
4. ✅ **Educational:** Excellent learning opportunity
5. ⚠️ **Challenging:** Requires significant expertise

### Recommended First Steps

**If you're ready to proceed:**

1. **Start small:** Design a single ALU or cache bank as test
2. **Use OpenLane:** Run through full flow with test design
3. **Join shuttle:** Submit test design to Efabless
4. **Learn from results:** Iterate and improve
5. **Scale up:** Once confident, attempt full Vortex

**Immediate Actions (Week 1):**
```bash
# 1. Install OpenLane
git clone https://github.com/The-OpenROAD-Project/OpenLane.git
cd OpenLane
make

# 2. Run test design
make test

# 3. Familiarize with SkyWater PDK
git clone https://github.com/google/skywater-pdk.git

# 4. Study example designs
cd openlane/designs
ls  # See example designs
```

### Success Criteria

**Minimum Success:**
- [ ] Chip powers on
- [ ] JTAG works
- [ ] Can read/write registers

**Good Success:**
- [ ] Runs simple programs (vecadd)
- [ ] Achieves 100+ MHz
- [ ] Power < 5W

**Excellent Success:**
- [ ] Runs complex programs (sgemm)
- [ ] Achieves 200+ MHz
- [ ] Matches simulation results

---

## 🙋 FAQ

**Q: Do I need ASIC experience?**  
A: Yes, or find a mentor/partner with experience. This is an advanced project.

**Q: How long will it take?**  
A: 6-12 months from RTL freeze to working silicon.

**Q: What if something doesn't work?**  
A: Post-silicon debug is hard. Plan for 2-3 iterations (multi-year project).

**Q: Can I do this alone?**  
A: Possible but challenging. A team of 2-3 people is recommended.

**Q: What if I have zero budget?**  
A: Use OpenLane + Efabless tiny tapeout ($300). Start there.

**Q: Should I use 130nm or newer node?**  
A: 130nm is good for learning. Once proven, move to advanced nodes.

**Q: How do I learn ASIC design?**  
A: Take "Zero to ASIC" course, read books, practice with OpenLane.

---

**Document Version:** 1.0  
**Last Updated:** 2026-02-09  
**Author:** NativeChips Analysis Team  

**Good luck with your ASIC journey! 🚀🔬**

