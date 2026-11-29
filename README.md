# Graph neural network exercises

Hands-on notebooks introducing PyTorch Geometric and applying graph neural networks to proteins, street networks and LiDAR point clouds.

## Open in Google Colab

Use the Colab links below and run each notebook from the top. This repository is private: you need access to the GitHub repository and may need to authorize Colab to access it. You can also download a notebook and open it in [Google Colab](https://colab.research.google.com/) via **File → Upload notebook**. Save a copy in Google Drive to keep your changes; Colab runtimes and downloaded data are temporary.

| Notebook | Topic | Open |
| --- | --- | --- |
| [Introduction to PyTorch Geometric](output/jupyter-notebook/student-exercises-introduction.ipynb) | Small graphs, PyG data structures and graph visualisation. A good starting point. | [Open in Colab](https://colab.research.google.com/github/cactuskid/GNNs/blob/main/output/jupyter-notebook/student-exercises-introduction.ipynb) |
| [Protein binding-site practical](output/jupyter-notebook/protein-binding-practical.ipynb) | Residue contact graphs and binding-site prediction; includes student TODOs. | [Open in Colab](https://colab.research.google.com/github/cactuskid/GNNs/blob/main/output/jupyter-notebook/protein-binding-practical.ipynb) |
| [Protein binding-site solutions](output/jupyter-notebook/protein-binding-solutions.ipynb) | Completed version of the protein practical. | [Open in Colab](https://colab.research.google.com/github/cactuskid/GNNs/blob/main/output/jupyter-notebook/protein-binding-solutions.ipynb) |
| [Paris street networks](output/jupyter-notebook/student-exercises-map.ipynb) | Map road graphs and predict injury accident locations using road and traffic data. | [Open in Colab](https://colab.research.google.com/github/cactuskid/GNNs/blob/main/output/jupyter-notebook/student-exercises-map.ipynb) |
| [LiDAR point clouds](output/jupyter-notebook/student-exercises-lidar.ipynb) | Build point-cloud graphs and train a point-level GNN. | [Open in Colab](https://colab.research.google.com/github/cactuskid/GNNs/blob/main/output/jupyter-notebook/student-exercises-lidar.ipynb) |
| [Presentation graphics](output/jupyter-notebook/presentation-graphics.ipynb) | Generate graphics for presentations. | [Open in Colab](https://colab.research.google.com/github/cactuskid/GNNs/blob/main/output/jupyter-notebook/presentation-graphics.ipynb) |

## Runtime notes

- Notebook setup cells install their dependencies; data downloads require internet access.
- A GPU is optional for the introduction and protein practical, and can accelerate the street and LiDAR models. Choose one under **Runtime → Change runtime type**.
- The street and LiDAR notebooks download large datasets; LiDAR graph construction can require substantial RAM and disk space.
- Protein 3D visualisations require browser WebGL and access to the 3Dmol.js library.
