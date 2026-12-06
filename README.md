# Di transfer learning experiments

This project implements CIFAR-10 source pretraining, layer-wise PC/IPC analysis, and target transfer learning across models `M_0` through `M_6`.

## Main notebook

Open `pretrained_stat_18_full_en.ipynb` in Jupyter or Google Colab and run its setup and definition cells in order. The experiment grid is in section 16. Adjust its seed, sample-size, and replication lists before running if you want a smaller or different grid. Analysis cells after the grid read the logs produced by the experiments.

## Requirements

Use Python 3.10 or newer with PyTorch, NumPy, Matplotlib, pandas, and scikit-learn. The notebook imports the project's Python modules from the same directory. When the CIFAR-10 cache is absent, the loader can fetch the dataset through Hugging Face `datasets`; `torchvision` is used as a fallback.

## Data and results

The default data directory is `./data`. The CIFAR-10 cache is `data/cifar10_cached.pt`; if it is missing, the loader tries a local archive and then downloads the dataset. Experiment logs and reports are written under the configured `notebook_name` directory (currently `pretrained_stat_8`).
