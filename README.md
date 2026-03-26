# SGLang Kernel Wheel for DGX Spark 

This repository contains a pre‑built **sglang_kernel** wheel compiled for:
- **Python 3.10** (`cp310`)
- **ARM64 Linux** (`linux_aarch64`)
- **ABI3** (stable ABI)
- **CUDA 13.0** (as required by the build guide)

The wheel was built on an NVIDIA DGX Spark system following the official NVIDIA forum instructions:  
[Build SGLang from source on Blackwell Pro 6000/ DGX Spark](https://forums.developer.nvidia.com/t/build-sglang-from-source-on-blackwell-pro-6000-dgx-spark/360785)[web:1].

## Contents
- `dist/sglang_kernel-0.4.0-cp310-abi3-linux_aarch64.whl` – the compiled wheel.
- `build.log` – full output of the `pip wheel` / `python setup.py bdist_wheel` command.

## Installation
```bash
# Create a fresh venv (recommended)
python -m venv .sglang
source .sglang/bin/activate

# Install the wheel (no dependencies)
pip install --no-deps dist/sglang_kernel-0.4.0-cp310-abi3-linux_aarch64.whl

# Then install SGLang itself (as per the guide)
pip install sglang
