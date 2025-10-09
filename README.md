# PennyLane training with Keras 3
Demo showing how to use Pennylane with Keras 3 with full multi-backend support (TensorFlow, JAX, PyTorch).


__Author:__ [Vinayak Sharma](https://www.vinayak19th.me/);<br />
__Description:__ Demo showing how to integrate PennyLane QNodes into Keras 3 with full multi-backend support (TensorFlow, JAX, PyTorch) for training and Inference.<br />

<center>
<a target="_blank" href="https://colab.research.google.com/github/vinayak19th/PennyLane-Keras3/blob/main/demo.ipynb">
  <img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open In Colab"/>
</a>
</center>

While PennyLane does not support the qml.KerasLayer api since the transition from Keras 2 to Keras 3, we can still define a custom keras layer with certain modifications to allow for integration into keras models. Additionally, due to the multibackend support in Keras 3, these models can we trained using jax, pytorch or tensorflow. This demo will create a Keras 3 implementation of the Data-ReUploading models from the 'Quantum models as Fourier series ' demo.

In case its not installed already, go ahead and install keras and tensorflow. By default the pip package contains Keras 3. For further instructions you can look as this page. Remember to install CUDA enabled versions if you want GPU support.

## File Descriptions

| File Name | Description |
|-----------|-------------|
| [demo.ipynb](./demo.ipynb) | Notebook containing the demo on using Keras 3 with PennyLane |
| [requirements.txt](./requirements.txt) | List of required packages to run the demo |
| [requirements.txt](./requirements.in) | A short list of essential packages to run the demo|
| [model.keras](./model.keras) | Saved Keras 3 model containing the PennyLane QNode |
