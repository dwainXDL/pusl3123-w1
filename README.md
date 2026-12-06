# PUSL3123 W1 – CIFAR-10 Set Exercises (source code)

One notebook per exercise, all in the `notebooks/` folder:

| Notebook | Exercise |
|---|---|
| `Ex1_MLP.ipynb` | Ex1 – MLP (3 trainable layers) |
| `Ex2_CNN.ipynb` | Ex2 – CNN vs MLP |
| `Ex3_Regularisation.ipynb` | Ex3 – dropout and data augmentation |
| `Ex4_WidthDepth.ipynb` | Ex4 – CNN width and depth |

## How to reproduce

1. Install Python 3 and the packages (a virtual environment is recommended):

   ```bash
   python -m venv .venv
   source .venv/bin/activate          # Windows: .venv\Scripts\activate
   pip install -r notebooks/requirements.txt
   ```
   For a GPU, install the CUDA build of PyTorch from https://pytorch.org first. The notebooks also run on CPU (slower).
2. Open Jupyter **from the `notebooks/` folder** (all paths in the notebooks are relative to it):
   ```bash
   cd notebooks
   jupyter notebook
   ```
3. Run each notebook with *Kernel → Restart Kernel and Run All Cells*, **in order Ex1 → Ex4**. Ex2 reads Ex1's saved results from `notebooks/results/`.
4. CIFAR-10 (~170 MB) downloads automatically into `notebooks/data/` on the first run.

Outputs: tables in `notebooks/results/`, graphs in `notebooks/figures/`. The saved outputs in each notebook and in `notebooks/results/` are the numbers quoted in the report.

### Approximate training times (NVIDIA RTX 3070 Ti Laptop GPU)

Time spent in the training loops (as recorded in each notebook); running the whole notebook takes a little longer.

| Notebook | Training runs | Training time |
|---|---|---|
| `Ex1_MLP.ipynb` | 1 MLP | about 40 s (37–41 s between runs) |
| `Ex2_CNN.ipynb` | 1 CNN | about 50 s (47–49 s between runs) |
| `Ex3_Regularisation.ipynb` | 4 CNNs | about 4–5 min (47–82 s per model, across two runs) |
| `Ex4_WidthDepth.ipynb` | 6 CNNs | about 5 min (42–61 s per model, across three runs) |

Add a few minutes for the first CIFAR-10 download. On CPU only, expect it to be much slower.

## Settings shared by all notebooks

Seed 42; 45,000 train / 5,000 validation split of the official training set; official 10,000-image test set used only for the final evaluation; batch size 128; 20 epochs; Adam, learning rate 0.001; cross-entropy loss. The CNN notebooks (Ex2–Ex4) also set `torch.backends.cudnn.deterministic = True` and `torch.backends.cudnn.benchmark = False` so GPU runs are repeatable.

## Tested environment

Python 3.14.4. The required packages and the versions we tested are listed in `notebooks/requirements.txt`. All notebooks were run on an NVIDIA RTX 3070 Ti Laptop GPU.
With the same seed, re-running Ex1 on this machine gave identical results. Other GPUs, CPU, or other library versions can give slightly different numbers.
