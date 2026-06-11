## Installation Guide
### System Requirements

GAU-AI has been tested on:

* Linux (Ubuntu 20.04+)

### Required Software

* Python 3.10 or later
* PLINK v1.9 or v2.0
* ADMIXTURE
* Git

### Clone Repository

```bash
git clone https://github.com/username/GAU-AI.git
cd GAU-AI
```

### Create Environment

```bash
conda create -n gauai python=3.10
conda activate gauai
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Verify Installation

```bash
python test_installation.py
```

Expected output:

```text
GAU-AI installation successful
```

### Optional Dependencies

* Streamlit (Web Interface)
* Jupyter Notebook
* GPU-enabled PyTorch
* XGBoost


