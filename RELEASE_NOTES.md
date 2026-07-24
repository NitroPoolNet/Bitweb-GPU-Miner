# Bitweb GPU Miner Release Notes

## Version 1.1.0

Bitweb v1.1.0 is the first public release of the dedicated Bitweb Argon2id GPU miner on both Linux and Windows.

### Downloads

- `bitweb-gpu-miner-linux-x64.tar.gz`
- `bitweb-gpu-miner-windows-x64.zip`

### Included in This Release

- Dedicated Argon2id mining for Bitweb
- NVIDIA CUDA support
- NVIDIA and AMD OpenCL support
- NitroPool integration
- AU, EU and US NitroPool region selection
- Automatic NitroPool port and password configuration
- Simple wallet-only launch command
- Automatic GPU detection
- Multiple GPU support
- Optimised CUDA and OpenCL Argon2id kernels
- GPU telemetry reporting every minute
- NVIDIA telemetry through NVML on Linux and Windows
- AMD telemetry through Linux `amdgpu`
- AMD telemetry through the Windows ADLX driver interface
- GPU utilisation, temperature, graphics clock, power and fan reporting when supported
- Five-minute Miner Report with interval and session statistics
- Submitted, accepted, stale, rejected and block-solved share counters
- Scalable network, Stratum, target and share-difficulty display
- Correct Argon2id difficulty display scaling
- High and low share-difficulty reporting
- `NitroMiner-GPU-1.1.0` Stratum client identification
- Portable 64-bit Linux and Windows release packages
- Bundled CUDA/OpenCL GPU support library
- Bundled OpenCL kernel
- SHA-256 release checksums

### Platform Packages

The Linux package includes:

- `bitweb`
- `libmm_gpu_gate.so`
- `data/kernels/argon2_kernel.cl`
- Linux README and release notes

The Windows package includes:

- `bitweb.exe`
- `libmm_gpu_gate.dll`
- `data/kernels/argon2_kernel.cl`
- Required Windows runtime DLLs
- `hashes.txt`
- Windows README and release notes

## Running Bitweb

### Linux

```bash
./bitweb YOUR_WALLET_ADDRESS
```

### Windows

```powershell
.\bitweb.exe YOUR_WALLET_ADDRESS
```

Bitweb will ask you to select your nearest NitroPool region and preferred GPU backend.

OpenCL and CUDA performance can vary between GPU models. Test both backends to determine which performs best on your hardware.

## GPU Telemetry

Bitweb displays available GPU utilisation, temperature, graphics clock, power and fan telemetry every minute.

- NVIDIA telemetry uses NVML on Linux and Windows
- AMD telemetry uses the Linux `amdgpu` interface
- AMD telemetry uses the Windows ADLX driver interface

Metric availability depends on the GPU, driver and operating environment. Unsupported values may display as `N/A`. Telemetry should not be treated as a replacement for the GPU manufacturer’s monitoring software.

## Hardware Warning

Mining places a sustained, intensive load on your GPU and may significantly increase temperature, fan speed, power consumption and component wear.

Ensure that:

- Your GPU cooling system is clean and operating correctly
- Your computer has adequate airflow
- GPU temperatures remain within the manufacturer’s recommended limits
- Your power supply is suitable for sustained GPU load
- Any overclocking or undervolting settings are stable
- You stop mining if the GPU overheats, becomes unstable or produces errors

## Disclaimer

Bitweb GPU Miner is provided as-is and without warranty.

Use this software entirely at your own risk. Cryptocurrency mining can place significant stress on computer hardware. The developers, NitroPool and its contributors are not responsible for hardware damage, data loss, lost earnings, power costs, instability or any other loss resulting from the use of this software.

Users are responsible for monitoring and safely operating their own hardware.
