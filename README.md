# BiSR-ST

BiSR-ST is a notebook-based workflow for spatial domain identification and gene-expression reconstruction in Visium data. The tutorials cover human dorsolateral prefrontal cortex (DLPFC) section 151674 and Human Breast Cancer Block A Section 1.

## Installation and execution

Use Python 3.9.23 to match the notebook environment. From the repository root, run:

```bash
python -m pip install -r requirements.txt
python -m jupyterlab
```

Open either notebook under `tutorials/`, select the Python kernel associated with that environment, and run the cells in order. The notebooks locate `Data/` and the shared `utils.py` from the project root or `tutorials/`. They use CUDA when available and otherwise run on the CPU. For GPU use, install a PyTorch 2.8.0 wheel for your CUDA setup.

See [LICENSE.md](LICENSE.md) for the software license.
