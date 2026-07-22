# MiniGPTModel

A compact GPT-style language model demo implemented in PyTorch.

This repository contains a small transformer-based model trained on a tiny toy corpus. It demonstrates:
- token and positional embeddings
- self-attention and multi-head attention
- transformer blocks with residual connections
- next-token generation from a seed prompt

## Files
- `demo.py` — training and text generation demo
- `transformer_blocks.py` — transformer building blocks used by the model

## Requirements
- Python 3.8+ (recommended)
- PyTorch with CPU or CUDA support

## Setup
1. Install Python if not already installed.
2. Install PyTorch for your system using the official guide:
   - https://pytorch.org/get-started/locally/
3. Optionally install CUDA drivers if you want GPU acceleration.

## Usage
From the repository folder, run:

```bash
python demo.py
```

The script will train a tiny GPT-like model on a small toy dataset and then generate a sample sequence starting from the prompt `hello`.

## Notes
- The model is intentionally small and designed for learning and experimentation.
- If you have a CUDA-enabled GPU, PyTorch will use it automatically when available.
- Training runs for a fixed number of epochs inside `demo.py` and prints loss updates during training.
