
# `kt.accelerator`


## `auto_select`

```python
kt.accelerator.auto_select(verbose: bool = True) -> 'tf.distribute.Strategy'
```

*Automatically select an accelerator depending on availability, and in the following order: TPU, GPU, CPU.*

| Parameter | Type | Default | Description |
|-|-|-|-|
| **verbose** | *bool* | `True` | Whether to display which device was selected.

