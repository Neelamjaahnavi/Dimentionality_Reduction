# Dimensionality Reduction & Visualization Lab

An end-to-end Python pipeline comparing linear and non-linear dimensionality reduction algorithms (**PCA**, **t-SNE**, and **UMAP**) for high-dimensional dataset visualization and feature reduction.

## Features

- **PCA (Principal Component Analysis):** Fast linear projection capturing global variance.
- **t-SNE (t-Distributed Stochastic Neighbor Embedding):** Non-linear manifold learning preserving local neighborhood structures.
- **UMAP (Uniform Manifold Approximation and Projection):** Fast non-linear technique balancing both local and global data topology.
- **Automated Visualization:** Exports comparative 2D projection scatter plots directly to an output directory.

## Directory Structure

```text
Dimensionality_Reduction/
├── data/                      # Auto-downloaded or local datasets
├── outputs/                   # Saved visualization plots (.png)
├── src/
│   ├── __init__.py            # Package initializer
│   ├── data_loader.py         # Dataset loading and standardization
│   └── reducers.py            # Dimensionality reduction wrappers
├── .gitignore                 # Git ignore rules
├── README.md                  # Project documentation
├── main.py                    # Pipeline execution script
└── requirements.txt           # Dependency list
```

## Getting Started
## Prerequisites
- Python 3.10 or higher installed.

## Installation
Clone the repository:

```Bash
git clone [https://github.com/Neelamjaahnavi/Dimensionality_Reduction.git](https://github.com/Neelamjaahnavi/Dimensionality_Reduction.git)
cd Dimensionality_Reduction
```
Install dependencies:

```Bash
pip install -r requirements.txt
```

## Execution
Run the main pipeline script to generate projections and save plot figures:

```Bash
python main.py
```

License
Distributed under the MIT License.
