# Development Setup

## Environment Setup

### System Requirements
- CUDA-capable GPU or AMD GPU
- Python 3.8+
- Git
- Virtual environment tool (venv/conda)

### Basic Setup
```bash
# Clone repository
git clone https://github.com/DanielKim098/gpu-power-optimizer.git
cd gpu-power-optimizer

# Create virtual environment
python -m venv venv

# Activate environment
source venv/bin/activate  # Linux/Mac
# or
.\venv\Scripts\activate  # Windows

# Install development dependencies
pip install -e ".[dev]"
```

## Development Tools

### Required Tools
- pytest for testing
- black for code formatting
- flake8 for linting
- mypy for type checking

### IDE Setup

#### VSCode
```json
{
    "python.linting.enabled": true,
    "python.linting.flake8Enabled": true,
    "python.formatting.provider": "black",
    "editor.formatOnSave": true,
    "python.testing.pytestEnabled": true
}
```

#### PyCharm
- Enable pytest as test runner
- Set black as formatter
- Enable flake8 inspection

## Local Development

### Building
```bash
# Build package
python setup.py build

# Create distribution
python setup.py sdist bdist_wheel
```

### Testing
```bash
# Run all tests
pytest

# Run with coverage
pytest --cov=gpu_optimizer

# Run specific test file
pytest tests/test_core.py
```

## GPU Development Tips

### NVIDIA Setup
```bash
# Check GPU status
nvidia-smi

# Monitor GPU usage
watch -n 1 nvidia-smi
```

### AMD Setup
```bash
# Check GPU status
rocm-smi

# Monitor GPU usage
watch -n 1 rocm-smi
```