# Install

lightsim-quantum is a Rust workspace with a Python package on top. It needs
Rust 1.99 (the version is pinned in `rust-toolchain.toml`) and, for the
Python package, Python 3.10 or newer and maturin.

```bash
git clone https://github.com/su3co/lightsim-quantum
cd lightsim-quantum
cargo build --release -p lightsim-quantum-cli      # CLI: target/release/lightsim-quantum
./target/release/lightsim-quantum validate          # the CPU validation suite
```

Python package:

```bash
python -m venv .venv && source .venv/bin/activate
pip install maturin numpy pytest
maturin develop --release                          # builds lightsim_quantum._core
python -m pytest python/tests
```

## GPU build

The GPU kernels are Rust compiled to PTX with NVIDIA's cuda-oxide; the PTX is
committed (`crates/lightsim-quantum-cuda/ptx/`), so a CUDA build needs only
the CUDA driver and toolkit, not cuda-oxide:

```bash
cargo build --release -p lightsim-quantum-cli --features cuda
./target/release/lightsim-quantum info
./target/release/lightsim-quantum validate --gpu 0
maturin develop --release --features cuda          # Python with gpu_* functions
```

To rebuild the PTX after changing `kernels/cuda/`, install cuda-oxide and run
`scripts/build_kernels.sh` (PTX for sm_80, JIT-compiled by the driver for
Ampere through Blackwell: RTX PRO 6000 sm_120, GB10 sm_121;
`LIGHTSIM_PTX_ARCH` selects another target). `LIGHTSIM_QUANTUM_PTX=<file>`
makes a build load that PTX instead of the built-in one, to try a rebuilt
module without relinking.

## Portable GPU build (Vulkan, Metal)

The portable backend runs the same kernels on any Vulkan GPU (AMD, NVIDIA,
Intel) and on Apple GPUs through Metal. The kernels are Rust compiled to
SPIR-V with rust-gpu; the modules are committed
(`crates/lightsim-quantum-wgpu/spirv/`), so a build needs neither a nightly
toolchain nor a Vulkan SDK, only a driver at run time (Linux: Mesa or the
NVIDIA driver with the Vulkan loader `libvulkan.so.1`; macOS: nothing):

```bash
cargo build --release -p lightsim-quantum-cli --features wgpu   # aliases: vulkan, metal
./target/release/lightsim-quantum info                            # lists vulkan:N / metal:N
./target/release/lightsim-quantum validate --gpu metal:0           # or vulkan:0
maturin develop --release --features wgpu                         # Python with gpu_* functions
```

`--features cuda,wgpu` builds both backends. To rebuild the SPIR-V after
changing `kernels/spirv/`, run `scripts/build_spirv.sh` (it uses the nightly
toolchain rust-gpu pins, `kernels/spirv/rust-toolchain.toml`, with
`rust-src`, `rustc-dev` and `llvm-tools`; rustup installs it on first use,
and the first build compiles SPIRV-Tools with the system C++ compiler).
`LIGHTSIM_QUANTUM_SPV_F64=<file>` and `LIGHTSIM_QUANTUM_SPV_DS=<file>` load
a rebuilt f64 or double-single module instead of the built-in one.
Devices and precision: [gpu.md](gpu.md).

Commit the rebuilt PTX or SPIR-V with the kernel change. The committed
modules must be exactly what the kernel sources give:
`kernels/tools/check_artifacts.sh [cuda|spirv]` rebuilds them into a
temporary folder and requires each one byte-identical (for a PTX module that
differs it says whether only the function order changed or which function
bodies did). Run it for both backends before a release.

## With lightsim

lightsim is optional. Install it next to lightsim-quantum to compute
S-parameters and ring resonances of your own devices
(`lightsim_quantum.lightsim_bridge`); lightsim-quantum itself only needs the
resulting matrices.

## Cross-check packages

`pip install thewalrus strawberryfields perceval-quandela` enables
`python/tests/test_crosscheck.py`. They are never runtime dependencies.
Strawberry Fields 0.23 needs `numpy<2`, `scipy<1.14` and `setuptools<81`.

The speed benchmark (`benchmarks/speed.py`, `benchmarks/run_speed.sh`) puts
each package in its own environment, with lightsim-quantum installed from a
wheel in each:

* The Walrus, Strawberry Fields and Perceval;
* Piquasso (with TensorFlow, for its gradients);
* MrMustard 0.7.3 (Python 3.11, TensorFlow 2.15);
* Strawberry Fields with TensorFlow 2.15 (Python 3.11).

`benchmarks/run_speed_gpu.sh` runs the GPU half.
