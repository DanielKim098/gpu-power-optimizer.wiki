# Testing Guidelines

## Test Structure

### Unit Tests
```python
import unittest
from gpu_optimizer import GPUPowerOptimizer

class TestOptimizer(unittest.TestCase):
    def setUp(self):
        self.optimizer = GPUPowerOptimizer()
        
    def test_initialization(self):
        self.assertIsNotNone(self.optimizer)
        
    def test_power_limits(self):
        is_safe = self.optimizer.monitor_training(
            power_limit=250.0,
            temperature_limit=80.0
        )
        self.assertIsInstance(is_safe, bool)
```

### Integration Tests
```python
class TestFrameworkIntegration(unittest.TestCase):
    def test_pytorch_integration(self):
        import torch
        model = torch.nn.Linear(10, 10).cuda()
        self.optimizer.apply_power_optimizations(model)
        
    def test_tensorflow_integration(self):
        import tensorflow as tf
        model = tf.keras.Sequential()
        self.optimizer.apply_power_optimizations(model)
```

## Running Tests

### Basic Testing
```bash
# Run all tests
pytest

# Run specific test file
pytest tests/test_core.py

# Run with verbose output
pytest -v

# Run with coverage report
pytest --cov=gpu_optimizer
```

## Test Categories

### 1. Core Functionality
- Initialization tests
- Power monitoring tests
- Optimization tests

### 2. Framework Integration
- PyTorch compatibility
- TensorFlow compatibility
- Error handling

### 3. Performance Tests
- Power reduction verification
- Temperature monitoring
- Speed impact tests

## Best Practices

### Writing Tests
1. Test one feature at a time
2. Use clear test names
3. Include error cases
4. Document test purpose

### Test Documentation
```python
def test_batch_optimization(self):
    """
    Test batch size optimization with various inputs.
    
    Checks:
    - Optimal batch size is within bounds
    - Power consumption meets target
    - No performance degradation
    """
    # Test implementation
```

### Test Environment
- Clean environment for each test
- Consistent GPU state
- Proper resource cleanup
