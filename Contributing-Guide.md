# Contributing Guide

## Getting Started

### Prerequisites
- Python 3.8+
- CUDA/ROCm installed
- Git installed
- GitHub account

### Setup Development Environment
```bash
# Clone the repository
git clone https://github.com/DanielKim098/gpu-power-optimizer.git
cd gpu-power-optimizer

# Create virtual environment
python -m venv venv
source venv/bin/activate  # Linux/Mac
# or
.\venv\Scripts\activate  # Windows

# Install dependencies
pip install -e ".[dev]"
```

## Development Workflow

### 1. Create a Branch
```bash
git checkout -b feature/your-feature-name
# or
git checkout -b fix/your-fix-name
```

### 2. Code Style
- Follow PEP 8
- Use type hints
- Write docstrings
- Keep functions focused

### 3. Testing
```bash
# Run all tests
pytest tests/

# Run specific test
pytest tests/test_core.py

# Run with coverage
pytest --cov=gpu_optimizer tests/
```

## Pull Request Process

1. **Update Documentation**
   - Add/update docstrings
   - Update relevant wiki pages
   - Update README if needed

2. **Create Pull Request**
   - Clear description
   - Link related issues
   - Include test results

3. **Code Review**
   - Address review comments
   - Update PR as needed
   - Maintain discussion

## Contribution Guidelines

### Code Contributions
- Write clear commit messages
- Keep PRs focused
- Include tests
- Document changes

### Documentation
- Clear and concise
- Include examples
- Update benchmarks
- Fix typos

### Issue Reports
- Use issue templates
- Include system info
- Provide reproduction steps
- Be specific

## Community Guidelines

- Be respectful
- Help others
- Follow code of conduct
- Stay focused