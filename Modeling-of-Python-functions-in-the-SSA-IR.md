Consider the [following Python function](https://github.com/ponder-lab/mead-baseline/blob/4411029050d5549b34c75fe205451d6a1e80d335/mead/api_examples/pretrain_paired_tf.py#L75-L77) defined in file `pretrain_paired_tf.py`:

```python
def get_num_samples(sample_md):
    yml = read_yaml_tf(sample_md)
    return yml['num_samples']
```

The `MethodReference` corresponding to this function is:

    < PythonLoader, Lscript pretrain_paired_tf.py/get_num_samples, do()LRoot; >

The `TypeReference` corresponding to this function is:

    <PythonLoader,Lscript pretrain_paired_tf.py/get_num_samples>

Thus, it would seem that Python functions are modeled as objects and the "method" part of the `MethodReference` is a synthetic `do()`. This decision makes sense if you think of how functions are handled in Python; they are first-class entities (objects). From the above example, `get_num_samples()` is an instance of the "class" `script pretrain_paired_tf.py/get_num_samples` and the method that executes when `get_num_samples()` runs is `do()`.