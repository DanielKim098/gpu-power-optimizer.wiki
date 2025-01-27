# API Reference

Complete API documentation for GPU Power Optimizer.

## GPUPowerOptimizer Class

### Constructor
```python
optimizer = GPUPowerOptimizer()
```
Initializes the optimizer and performs initial GPU metrics collection.

### Methods

#### apply_power_optimizations
```python
def apply_power_optimizations(self, model: Union[torch.nn.Module, tf.keras.Model]) -> None
```
**Parameters:**
- `model`: PyTorch or TensorFlow model to optimize

**Returns:** None

**Description:**
Applies power optimization techniques to the model, including FP16 conversion and memory optimization.

#### optimize_batch_size
```python
def optimize_batch_size(
    self, 
    model: Union[torch.nn.Module, tf.keras.Model],
    sample_input: Union[torch.Tensor, tf.Tensor],
    target_power: float
) -> int
```
**Parameters:**
- `model`: Neural network model
- `sample_input`: Example input tensor
- `target_power`: Target power consumption in watts

**Returns:**
- Optimal batch size (int)

#### monitor_training
```python
def monitor_training(
    self,
    power_limit: float,
    temperature_limit: float = 80.0
) -> bool
```
**Parameters:**
- `power_limit`: Maximum power consumption (watts)
- `temperature_limit`: Maximum GPU temperature (celsius)

**Returns:**
- Safety status (bool)

#### suggest_power_efficient_config
```python
def suggest_power_efficient_config(self) -> Dict[str, Any]
```
**Returns:**
Dictionary containing:
- `recommended_batch_size_factor`: float
- `memory_management_tips`: List[str]
- `runtime_optimization_tips`: List[str]

## PowerMetrics Class

```python
@dataclass
class PowerMetrics:
    power_usage: float    # Current power consumption (Watts)
    temperature: float    # Current temperature (Celsius)
    clock_speed: int      # Current clock speed (MHz)
    memory_clock: int     # Memory clock speed (MHz)
```

## Error Handling

All methods include proper error handling for:
- GPU availability
- Memory constraints
- Temperature limits
- Power thresholds