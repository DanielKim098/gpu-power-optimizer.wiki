# Configuration Options

Detailed configuration options for GPU Power Optimizer.

## Core Settings

### Power Limits
```python
optimizer = GPUPowerOptimizer()

# Set power limits
optimizer.monitor_training(
    power_limit=200.0,     # Maximum power draw (watts)
    temperature_limit=75.0  # Maximum temperature (celsius)
)
```

### Batch Size Optimization
```python
# Dynamic batch size optimization
optimal_batch = optimizer.optimize_batch_size(
    model=model,
    sample_input=inputs,
    target_power=180.0     # Target power consumption
)
```

## Advanced Configuration

### Memory Management
```python
config = optimizer.suggest_power_efficient_config()
print(config['memory_management_tips'])

# Manual memory management
torch.cuda.empty_cache()  # PyTorch
tf.keras.backend.clear_session()  # TensorFlow
```

### Framework-Specific Options

#### PyTorch
```python
# Enable automatic mixed precision
model.half()

# Enable gradient checkpointing
model.gradient_checkpointing_enable()
```

#### TensorFlow
```python
# Enable mixed precision
tf.keras.mixed_precision.set_global_policy('mixed_float16')

# Memory growth settings
gpus = tf.config.list_physical_devices('GPU')
for gpu in gpus:
    tf.config.experimental.set_memory_growth(gpu, True)
```

## Environmental Variables
- `CUDA_VISIBLE_DEVICES`: Control GPU visibility
- `TF_FORCE_GPU_ALLOW_GROWTH`: Dynamic memory allocation
- `PYTORCH_CUDA_ALLOC_CONF`: PyTorch memory allocator settings

## Best Practices
- Start with default settings
- Monitor and adjust based on your workload
- Consider power-temperature tradeoffs
- Test configuration changes incrementally