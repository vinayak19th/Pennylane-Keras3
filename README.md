<a target="_blank" href="https://colab.research.google.com/github/vinayak19th/PennyLane-Keras3/blob/main/demo.ipynb">
  <img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open In Colab"/>
</a>


> NOTE: This functionality has been integrated into a PyPI package - [![PyPI](https://img.shields.io/badge/PyPI-3775A9?logo=pypi&logoColor=fff)](https://pypi.org/project/pennylane-keras3-layer/)  [[Source Code]](https://github.com/vinayak19th/pennylane-keras-layer)

# PennyLane training with Keras 3
Demo showing how to use Pennylane with Keras 3 with full multi-backend support (TensorFlow, JAX, PyTorch).


__Author:__ [Vinayak Sharma](https://www.vinayak19th.me/);<br />
__Description:__ Demo showing how to integrate PennyLane QNodes into Keras 3 with full multi-backend support (TensorFlow, JAX, PyTorch) for training and Inference.<br />

While PennyLane does not support the qml.KerasLayer api since the transition from Keras 2 to Keras 3, we can still define a custom keras layer with certain modifications to allow for integration into keras models. Additionally, due to the multibackend support in Keras 3, these models can be trained using jax, pytorch or tensorflow. This demo will create a Keras 3 implementation of the Data-ReUploading models from the 'Quantum models as Fourier series ' demo.

In case its not installed already, go ahead and install keras and tensorflow. By default the pip package contains Keras 3. For further instructions you can look as this page. Remember to install CUDA enabled versions if you want GPU support.

## Jax-Specific Optimizations
The custom-layer implementation is optimized for jax to allow for faster training. The main optimization is the use of the jax.jit decorator to compile the forward pass of the custom layer. This allows for faster training and inference.

A `use_jax_python` is used to select which pennylane jax interface to use based on if we need to include support for computing the backward pass of vector-valued QNodes or if we prefer using `jax.jit` to compile entire circuit (More details in the [Pennylane-Jax Docs](https://docs.pennylane.ai/en/stable/introduction/interfaces/jax.html)).

When not using the 'jax' backend (not jax-python), pennylane circuits are automatically compiled with `jax.jit`. This includes the device creation for randomness support. This requires a small change to the forward pass as we can't use `keras.variables` as inputs to jax.jit compiled functions. Therefore, we need to use the `.value` attribute of the keras variable to access the underlying `jax.array`.

## File Descriptions

| File Name | Description |
|-----------|-------------|
| [demo.ipynb](./demo.ipynb) | Notebook containing the demo on using Keras 3 with PennyLane |
| [requirements.txt](./requirements.txt) | List of required packages to run the demo |
| [requirements.in](./requirements.in) | A short list of essential packages to run the demo|
| [model.keras](./model.keras) | Saved Keras 3 model containing the PennyLane QNode |
