# Vortex GPGPU - Quick Start Guide 🚀

**Get up and running with Vortex in under 30 minutes!**

---

## 📋 Prerequisites

### Supported Operating Systems
- Ubuntu 18.04, 20.04, 22.04, 24.04
- CentOS 7

### Disk Space Requirements
- **Minimum**: 10 GB for source + basic toolchain
- **Recommended**: 30 GB for full toolchain + builds
- **FPGA Development**: 50+ GB (includes Vivado/Quartus)

---

## ⚡ Quick Setup (5 Steps)

### Step 1: Clone Repository
```bash
git clone --depth=1 --recursive https://github.com/vortexgpgpu/vortex.git
cd vortex
```

### Step 2: Install System Dependencies
```bash
sudo ./ci/install_dependencies.sh
```

**What this installs:**
- Build tools (gcc, make, cmake)
- Libraries (libelf, libboost, uuid-dev)
- Python 3
- Other system packages

### Step 3: Configure Build
```bash
mkdir build
cd build

# For 32-bit RISC-V (RV32)
../configure --xlen=32 --tooldir=$HOME/tools

# OR for 64-bit RISC-V (RV64)
../configure --xlen=64 --tooldir=$HOME/tools
```

**Configuration creates:**
- `config.mk` - Build configuration
- `Makefile` - Main build file
- `ci/toolchain_*.sh` - Toolchain scripts

### Step 4: Install Prebuilt Toolchain
```bash
./ci/toolchain_install.sh --all
```

**This downloads and installs (~5-10 minutes):**
- LLVM + POCL (OpenCL compiler)
- RISC-V GNU Toolchain
- Verilator (RTL simulator)
- Yosys + Sv2v (synthesis tools)

**Location:** `$HOME/tools/` (or specified `--tooldir`)

### Step 5: Set Environment Variables
```bash
source ./ci/toolchain_env.sh
```

**IMPORTANT:** Run this **every time** you open a new terminal!

**Tip:** Add to your `~/.bashrc` to automate:
```bash
echo "source /path/to/vortex/build/ci/toolchain_env.sh" >> ~/.bashrc
```

---

## 🎯 Build Vortex

### Build Everything
```bash
make -s
```

**This builds (~5-15 minutes):**
- SimX (C++ simulator)
- RTLSim (Verilator RTL simulator)
- Runtime libraries
- Kernel libraries
- Test applications

### Verify Build Success
```bash
ls -lh sim/simx/simx         # Should show SimX binary
ls -lh sim/rtlsim/simX       # Should show RTLSim binary
ls -lh runtime/              # Should show libvortex_*.so
```

---

## 🧪 Run Your First Demo

### Demo 1: Vector Addition (SimX - Fast!)
```bash
./ci/blackbox.sh --driver=simx --cores=2 --app=vecadd
```

**Expected output:**
```
PASSED!
Elapsed time: X ms
```

**What just happened?**
1. Compiled `vecadd` OpenCL kernel to RISC-V
2. Loaded kernel into SimX simulator
3. Executed on 2 GPU cores
4. Verified correctness

### Demo 2: Matrix Multiplication (SimX)
```bash
./ci/blackbox.sh --driver=simx --cores=4 --warps=4 --app=sgemm
```

**More cores + warps = more parallelism!**

### Demo 3: RTL Simulation (Cycle-Accurate)
```bash
./ci/blackbox.sh --driver=rtlsim --cores=1 --app=vecadd
```

**Note:** RTL sim is ~10-100x slower than SimX, but cycle-accurate!

---

## 📊 Understanding the Output

```bash
./ci/blackbox.sh --driver=simx --cores=2 --app=vecadd
```

**Sample output:**
```
Building vecadd...
Loading kernel...
Running on device: Vortex
  Cores: 2
  Warps/Core: 4
  Threads/Warp: 4
Allocating buffers...
Copying data to device...
Executing kernel...
Copying results from device...
Verifying results...
PASSED!
Elapsed time: 123 ms
```

---

## 🔧 Configuration Options

### Blackbox Script Options

```bash
./ci/blackbox.sh [OPTIONS]

Common Options:
  --driver=<driver>     Simulator: simx, rtlsim, opae, xrt (default: simx)
  --app=<name>          Test application name (e.g., vecadd, sgemm)
  --cores=<N>           Number of cores (default: 1)
  --warps=<N>           Warps per core (default: 4)
  --threads=<N>         Threads per warp (default: 4)
  --debug=<0-3>         Debug level: 0=none, 3=verbose (default: 0)
  --l2cache             Enable L2 cache
  --l3cache             Enable L3 cache
```

### Example Configurations

#### Minimal (1 core, fast)
```bash
./ci/blackbox.sh --driver=simx --cores=1 --app=vecadd
```

#### Medium (4 cores, 8 warps)
```bash
./ci/blackbox.sh --driver=simx --cores=4 --warps=8 --app=sgemm
```

#### Large (16 cores, with caches)
```bash
./ci/blackbox.sh --driver=simx --cores=16 --warps=8 --l2cache --l3cache --app=sgemm
```

#### RTL Simulation (slow but accurate)
```bash
./ci/blackbox.sh --driver=rtlsim --cores=1 --app=vecadd
```

#### Debug Mode (verbose output)
```bash
./ci/blackbox.sh --driver=simx --cores=2 --app=vecadd --debug=3
```

---

## 📱 Available Applications

### Test Applications (tests/opencl/)

| Application | Description | Complexity |
|-------------|-------------|------------|
| **vecadd** | Vector addition | ⭐ Simple |
| **saxpy** | SAXPY (a*X+Y) | ⭐ Simple |
| **dotproduct** | Dot product | ⭐⭐ Medium |
| **sgemm** | Matrix multiply | ⭐⭐⭐ Complex |
| **transpose** | Matrix transpose | ⭐⭐ Medium |
| **sfilter** | Sobel filter | ⭐⭐ Medium |
| **nearn** | Nearest neighbor | ⭐⭐⭐ Complex |
| **bfs** | Breadth-first search | ⭐⭐⭐ Complex |
| **kmeans** | K-means clustering | ⭐⭐⭐ Complex |
| **blackscholes** | Options pricing | ⭐⭐⭐ Complex |

**Run any application:**
```bash
./ci/blackbox.sh --app=<name>
```

---

## 🧰 Common Commands

### Building

```bash
# Build everything
make -s

# Build specific component
make -s -C sim/simx        # SimX simulator
make -s -C sim/rtlsim      # RTL simulator
make -s -C runtime         # Runtime libraries
make -s -C tests/opencl    # Test applications

# Clean
make clean                 # Clean all
make -C sim/simx clean     # Clean SimX only
```

### Testing

```bash
# Run single test
./ci/blackbox.sh --app=vecadd

# Run regression suite
./ci/regression.sh

# Run RISC-V ISA tests
make -C tests/riscv run

# Run OpenCL tests
make -C tests/opencl run
```

### Debugging

```bash
# Enable debug trace (level 0-3)
./ci/blackbox.sh --app=vecadd --debug=3

# Debug output saved to:
# - simx: prints to stdout
# - rtlsim: creates trace.vcd (waveform file)

# View waveform (RTL only)
gtkwave trace.vcd          # If GTKWave installed
```

---

## 🐛 Troubleshooting

### Problem: "Command not found" after build

**Solution:** Source the environment script!
```bash
source ./ci/toolchain_env.sh
```

### Problem: Build fails with "missing library"

**Solution:** Install system dependencies
```bash
sudo ./ci/install_dependencies.sh
```

### Problem: "Cannot find toolchain"

**Solution:** Reinstall toolchain
```bash
./ci/toolchain_install.sh --all
```

### Problem: RTL simulation is very slow

**This is normal!** RTL simulation is 10-100x slower than SimX.
- Use SimX for development
- Use RTLSim only for final verification

### Problem: Test fails with "mismatch"

**Possible causes:**
1. Configuration mismatch (kernel vs. hardware)
2. Bug in kernel code
3. Hardware configuration issue

**Debug steps:**
```bash
# Run with debug output
./ci/blackbox.sh --app=<name> --debug=3

# Check configuration
./ci/blackbox.sh --app=<name> --cores=1 --warps=1

# Try simpler app
./ci/blackbox.sh --app=vecadd
```

### Problem: "Out of memory" during build

**Solution:** Reduce parallelism
```bash
make -s -j2   # Use only 2 parallel jobs
```

---

## 📚 Next Steps

### Learn More

1. **Architecture**: Read [docs/microarchitecture.md](docs/microarchitecture.md)
2. **Simulation**: Read [docs/simulation.md](docs/simulation.md)
3. **Debugging**: Read [docs/debugging.md](docs/debugging.md)
4. **API**: Check `runtime/include/vortex.h`

### Develop Your Own Kernel

1. **Copy template:**
   ```bash
   cd tests/opencl
   cp -r vecadd my_kernel
   cd my_kernel
   ```

2. **Edit kernel:**
   ```bash
   vim kernel.cl    # OpenCL kernel code
   vim main.cc      # Host code
   ```

3. **Build:**
   ```bash
   make
   ```

4. **Run:**
   ```bash
   cd ../../..
   ./ci/blackbox.sh --app=my_kernel
   ```

### Explore Hardware

1. **View RTL:**
   ```bash
   cd hw/rtl
   ls core/          # Core pipeline
   ls cache/         # Cache subsystem
   vim VX_core.sv    # Core top-level
   ```

2. **Run synthesis:**
   ```bash
   cd hw/syn/yosys
   make
   ```

3. **Modify configuration:**
   ```bash
   vim hw/rtl/VX_config.vh
   # Change NUM_CORES, NUM_WARPS, etc.
   # Rebuild and test
   ```

### Run on FPGA

See FPGA-specific guides:
- **Intel FPGAs**: [docs/fpga_setup.md](docs/fpga_setup.md) (Arria/Stratix)
- **Xilinx FPGAs**: [docs/fpga_setup.md](docs/fpga_setup.md) (Alveo/Versal)

---

## 💬 Getting Help

### Documentation
- Main docs: [docs/index.md](docs/index.md)
- README: [README.md](README.md)
- Website: https://vortex.cc.gatech.edu/

### Community
- GitHub Issues: https://github.com/vortexgpgpu/vortex/issues
- Discussions: https://github.com/vortexgpgpu/vortex/discussions

### Report Bugs
1. Check existing issues
2. Provide full error message
3. Include configuration (cores, warps, etc.)
4. Specify OS and software versions

---

## ✅ Verification Checklist

After setup, verify everything works:

- [ ] System dependencies installed (`./ci/install_dependencies.sh`)
- [ ] Configured build directory (`../configure`)
- [ ] Toolchain installed (`./ci/toolchain_install.sh --all`)
- [ ] Environment sourced (`source ./ci/toolchain_env.sh`)
- [ ] Built successfully (`make -s`)
- [ ] SimX test passes (`./ci/blackbox.sh --app=vecadd`)
- [ ] RTLSim test passes (`./ci/blackbox.sh --driver=rtlsim --app=vecadd`)
- [ ] Multiple apps work (try `sgemm`, `saxpy`, etc.)

**If all checks pass: 🎉 You're ready to use Vortex!**

---

## 📖 Quick Reference Card

### Essential Commands

```bash
# Setup (once)
./ci/install_dependencies.sh
../configure --xlen=32 --tooldir=$HOME/tools
./ci/toolchain_install.sh --all

# Build (after changes)
make -s

# Environment (every terminal)
source ./ci/toolchain_env.sh

# Run tests
./ci/blackbox.sh --app=vecadd
./ci/blackbox.sh --cores=4 --app=sgemm
./ci/regression.sh

# Debug
./ci/blackbox.sh --app=vecadd --debug=3
```

### Configuration Parameters

| Parameter | Default | Range | Description |
|-----------|---------|-------|-------------|
| `--cores` | 1 | 1-32+ | GPU cores |
| `--warps` | 4 | 1-16 | Warps per core |
| `--threads` | 4 | 1-32 | Threads per warp |
| `--driver` | simx | simx, rtlsim | Simulation backend |
| `--debug` | 0 | 0-3 | Debug verbosity |

### File Locations

| Item | Location |
|------|----------|
| **RTL Sources** | `hw/rtl/` |
| **Core Pipeline** | `hw/rtl/core/` |
| **Cache** | `hw/rtl/cache/` |
| **Simulators** | `sim/simx/`, `sim/rtlsim/` |
| **Runtime API** | `runtime/include/vortex.h` |
| **Test Apps** | `tests/opencl/` |
| **Docs** | `docs/` |

---

**Quick Start Version:** 1.0  
**Last Updated:** 2026-02-09  
**For:** Vortex GPGPU

**Happy GPU programming! 🚀**
