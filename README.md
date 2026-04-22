# Deep Generative Lab (VS Code Ready)

A cleaned and refactored GAN assignment project designed to run directly from VS Code without a runner file.

## Project structure

```text
Deep_Generative_Lab_VSCode/
├── .vscode/
│   ├── launch.json
│   └── settings.json
├── artifacts/
├── datasets/
│   └── raw/
│       ├── cicids/
│       └── quickdraw/
├── src/
│   └── deep_generative_lab/
│       ├── __init__.py
│       ├── utils/
│       │   ├── __init__.py
│       │   └── common.py
│       └── tasks/
│           ├── __init__.py
│           ├── synthetic_patterns_gan.py
│           ├── bloodmnist_image_dcgan.py
│           ├── cicids_network_tabular_gan.py
│           └── quickdraw_pizza_dcgan.py
└── requirements.txt
```

## How to run in VS Code terminal

Create a virtual environment and install dependencies:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

Run the files directly:

```powershell
python .\src\deep_generative_lab	asks\synthetic_patterns_gan.py
python .\src\deep_generative_lab	asksloodmnist_image_dcgan.py
python .\src\deep_generative_lab	asks\cicids_network_tabular_gan.py
python .\src\deep_generative_lab	asks\quickdraw_pizza_dcgan.py
```

## Dataset locations

### CICIDS
Put the CICIDS CSV file here:

```text
datasets/raw/cicids/Wednesday-workingHours.pcap_ISCX.csv
```

### QuickDraw Pizza
Put the QuickDraw `.npy` file here:

```text
datasets/raw/quickdraw/pizza.npy
```

QuickDraw file source:
- QuickDraw dataset repository: https://github.com/googlecreativelab/quickdraw-dataset

## Default epochs
- BloodMNIST: 20
- CICIDS: 20
- QuickDraw: 20

## Outputs
Generated results are saved inside `artifacts/`.
