# PyTorch Documentation

A growing collection of beginner-friendly PyTorch notes and runnable examples. This repository introduces core concepts progressively, starting with the fundamentals and expanding toward more advanced topics over time.

## Current Content

The primary notebook is [`fundamentals.ipynb`](fundamentals.ipynb), which currently covers:

- What PyTorch is and where it is used
- Importing PyTorch and checking the installed version
- Tensors
- Scalars: zero-dimensional tensors
- Vectors: one-dimensional tensors

## Getting Started

### Prerequisites

- Python 3
- Jupyter Notebook or JupyterLab
- PyTorch

Install Jupyter and PyTorch in a virtual environment:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install jupyter torch
```

### Run the Notebook

From the repository root:

```bash
jupyter notebook fundamentals.ipynb
```

You can also open the notebook with JupyterLab, VS Code, or another Jupyter-compatible editor.

## Repository Structure

```text
.
├── fundamentals.ipynb                 # Introductory PyTorch concepts and examples
└── .ipynb_checkpoints/                # Jupyter's automatic notebook backups
```

## Learning Roadmap

Additional topics will be added as the collection grows. Planned areas include:

- Tensor creation and attributes
- Tensor indexing and reshaping
- Tensor operations
- NumPy and PyTorch interoperability
- Automatic differentiation
- Dataset and dataloader workflows
- Neural network modules
- Training and evaluation loops
- Custom datasets and models
- Saving and loading models
- Debugging, optimization, and deployment

## Contributing

Contributions and improvements are welcome. When updating a notebook:

1. Use a clear section heading and keep explanations concise.
2. Prefer small, focused examples that demonstrate one concept.
3. Run all code cells before saving.
4. Use stable imports and avoid unnecessary external dependencies.
5. Keep the content organized from beginner to advanced topics.
