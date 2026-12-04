## Requirements

- Jupyter Notebook
- A CUDA-enabled build of PyTorch
- An NVIDIA GPU with a compatible driver

The code was tested on an NVIDIA GeForce RTX 2050 with PyTorch 2.7.1
and CUDA 11.8. Before running the full simulation, select a Jupyter kernel
with CUDA-enabled PyTorch and confirm that `torch.cuda.is_available()`
returns `True`.

## Runtime

Use the GPU for the full simulation. In my test, the notebook was still
running after two hours. Runtime depends on the hardware and simulation
settings.
