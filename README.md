# Graph neural network exercises

Hands-on notebooks introducing PyTorch Geometric and applying graph neural networks to proteins, street networks and LiDAR point clouds.

## Open in Google Colab

Use the Colab links below and run each notebook from the top. You can also download a notebook and open it in [Google Colab](https://colab.research.google.com/) via **File → Upload notebook**. Save a copy in Google Drive to keep your changes; Colab runtimes and downloaded data are temporary.

| Notebook | Topic | Open |
| --- | --- | --- |
| [Introduction to PyTorch Geometric](output/jupyter-notebook/student-exercises-introduction.ipynb) | Small graphs, PyG data structures and graph visualisation. A good starting point. | [Open in Colab](https://colab.research.google.com/github/cactuskid/GNNs/blob/main/output/jupyter-notebook/student-exercises-introduction.ipynb) |
| [Protein binding-site practical](output/jupyter-notebook/protein-binding-practical.ipynb) | Residue contact graphs and binding-site prediction; includes student TODOs. | [Open in Colab](https://colab.research.google.com/github/cactuskid/GNNs/blob/main/output/jupyter-notebook/protein-binding-practical.ipynb) |
| [Protein binding-site solutions](output/jupyter-notebook/protein-binding-solutions.ipynb) | Completed version of the protein practical. | [Open in Colab](https://colab.research.google.com/github/cactuskid/GNNs/blob/main/output/jupyter-notebook/protein-binding-solutions.ipynb) |
| [Paris street networks](output/jupyter-notebook/student-exercises-map.ipynb) | Map road graphs and predict injury accident locations using road and traffic data. | [Open in Colab](https://colab.research.google.com/github/cactuskid/GNNs/blob/main/output/jupyter-notebook/student-exercises-map.ipynb) |
| [LiDAR point clouds](output/jupyter-notebook/student-exercises-lidar.ipynb) | Build point-cloud graphs and train a point-level GNN. | [Open in Colab](https://colab.research.google.com/github/cactuskid/GNNs/blob/main/output/jupyter-notebook/student-exercises-lidar.ipynb) |
| [Presentation graphics](output/jupyter-notebook/presentation-graphics.ipynb) | Generate graphics for presentations. | [Open in Colab](https://colab.research.google.com/github/cactuskid/GNNs/blob/main/output/jupyter-notebook/presentation-graphics.ipynb) |

## Miniforge setup

Each notebook uses Miniforge and Mamba by default. Run its setup cell, select the named `Python (gnn-...)` kernel when prompted, and rerun the setup cells to install the dependencies. ProteinShake and PepData use pip inside the Mamba environment because they are unavailable in the configured Conda channels. Colab environments are temporary and must be recreated when the runtime is deleted.

The Colab VS Code extension may not expose newly registered kernels on a managed runtime. If the named kernel is unavailable, use a local Jupyter or VS Code kernel. The notebook bootstrap does not change the running kernel automatically.

### Create a shared environment yourself

On Linux x86-64, students who prefer to manage their environment can use the included CPU configuration:

```bash
mamba env create -f environment.yml
mamba run -n gnn-course python -m ipykernel install --user --name gnn-course --display-name "Python (gnn-course)"
```

Select **Python (gnn-course)** in the notebook kernel picker and set `USE_EXISTING_ENV = True` in its setup cell. The YAML includes dependencies for all notebooks. It uses CPU PyTorch; for NVIDIA GPU builds use the notebook's Miniforge setup. The LiDAR notebook's default Mamba GPU setup installs CUDA 12.1 packages and requires Linux x86-64.

## Colab resources and planning

Colab can provide GPUs on its free tier, but availability and usage limits change with demand and your recent use. Google does not publish a reliable wait time: a GPU may be available immediately, after a wait, or not in time for a class. Choose **Runtime → Change runtime type → GPU** and connect; if one is unavailable, try again later or continue with a CPU. Start setup before the practical and have a CPU or local-machine fallback. Paid plans can improve access but do not guarantee a particular GPU. See the [Colab FAQ](https://research.google.com/colaboratory/faq.html#resource-limits).

Free runtimes may disconnect when idle and can last up to 12 hours, depending on availability and usage; they can end earlier. Downloaded files and installed packages on the runtime are temporary. Save notebooks, results and any data you want to keep in Google Drive or download them before disconnecting.

### Will the data fit?

Google does not publish a fixed free-tier disk or RAM allowance. Check the space available in **your** session using `!df -h /content`, and system memory with `!free -h`. GPU memory is separate: use `!nvidia-smi` when connected to a GPU. Google Drive has a separate quota; buying more Drive space does not enlarge the runtime's local disk. Leave room for extracted files, packages and intermediate graphs as well as downloads.

| Notebook | Approximate data size and practical guidance |
| --- | --- |
| Introduction | Tiny built-in graph; CPU is sufficient. |
| Protein practical and solutions | About 37 MB compressed and 63 MB extracted for the residue archive. The full archive is loaded into memory before the smaller subset is selected; a GPU is optional. |
| Paris streets | The three historical traffic archives total about 637 MB compressed; the local CityNetwork data used here occupied about 100 MB, plus accident data and processing space. Full-graph GNN training can require substantial RAM and GPU memory; CPU training is much slower. |
| LiDAR | The two archives total about 1.0 GB compressed. The largest individual extracted scan is about 288 MB, and graph construction uses additional temporary disk space and potentially much more RAM. The notebook's full point-cloud graph can exceed free-session memory even when the files fit on disk; its training blocks are capped at 4,000 points. |

The disk sizes above are approximate measurements of the current files, not guarantees of peak resource use. We have not verified that the full Paris and LiDAR workflows fit every free Colab runtime. If a session runs out of memory, try a smaller graph or a local machine with more RAM; for LiDAR, increase the point spacing or reduce the neighborhood threshold before building the graph. Protein 3D visualisations also need browser WebGL and access to 3Dmol.js.
