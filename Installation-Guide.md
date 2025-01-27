# Installation Guide

## Prerequisites

Before installing GPU Power Optimizer, ensure your system meets these requirements:

### Hardware Requirements
- NVIDIA GPU (Compute Capability 6.0+) or AMD GPU (RDNA2+)
- Minimum 4GB GPU memory
- PCIe 3.0+ interface

### Software Requirements
- Python 3.8 or higher
- CUDA 11.0+ (for NVIDIA GPUs)
- ROCm 5.0+ (for AMD GPUs)
- PyTorch 1.12+ or TensorFlow 2.10+

## Installation Methods

### 1. Via pip (Recommended)

```bash
pip install gpu-power-optimizer
```

### 2. From Source

```bash
git clone https://github.com/DanielKim098/gpu-power-optimizer.git
cd gpu-power-optimizer
pip install -e .
```

## Verification

Verify the installation:
```python
from gpu_optimizer import GPUPowerOptimizer

# Should create optimizer instance without errors
optimizer = GPUPowerOptimizer()
```

## Troubleshooting

Common installation issues and solutions:

1. **CUDA/ROCm version mismatch**
   - Ensure CUDA/ROCm version matches your GPU driver
   - Install compatible toolkit version

2. **Missing Dependencies**
   - Install required frameworks first
   - Check system compatibility

3. **Permission Issues**
   - Use `--user` flag with pip
   - Check system permissions

For additional help, check our [Issues](https://github.com/DanielKim098/gpu-power-optimizer/issues) page.