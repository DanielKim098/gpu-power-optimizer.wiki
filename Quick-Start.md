# Quick Start

Get started with GPU Power Optimizer in minutes.

## Basic Usage

```python
from gpu_optimizer import GPUPowerOptimizer

# Initialize optimizer
optimizer = GPUPowerOptimizer()

# Load your model (PyTorch example)
model = your_model.cuda()

# Apply power optimizations
optimizer.apply_power_optimizations(model)
```

## Framework Examples

### PyTorch

```python
import torch
import torchvision.models as models

# Load a pretrained model
model = models.resnet50(pretrained=True).cuda()

# Initialize optimizer
optimizer = GPUPowerOptimizer()

# Apply optimizations
optimizer.apply_power_optimizations(model)

# Get optimal batch size
optimal_batch = optimizer.optimize_batch_size(
    model=model,
    sample_input=torch.randn(32, 3, 224, 224).cuda(),
    target_power=200.0
)
```

### TensorFlow
```python
import tensorflow as tf

# Enable mixed precision
tf.keras.mixed_precision.set_global_policy('mixed_float16')

# Initialize optimizer
optimizer = GPUPowerOptimizer()

# Create and optimize your model
model = tf.keras.applications.ResNet50()
optimizer.apply_power_optimizations(model)
```

## Monitoring

```python
# Monitor during training
is_safe = optimizer.monitor_training(
    power_limit=250.0,    # watts
    temperature_limit=80.0 # celsius
)

if not is_safe:
    print("Power or temperature limits exceeded!")
```

## Next Steps
- Check [Configuration Options](Configuration-Options) for advanced settings
- See [Best Practices](Best-Practices) for optimization tips
- View [Performance Benchmarks](Performance-Benchmarks) for efficiency metrics

