## Local Environment Setup

To reproduce the command-line workflows in this repository locally without relying on an external remote server, configure a dedicated `genomics` Conda environment using **Bioconda**.

### 1. Operating System Prerequisites

#### Windows (via WSL2)

Bioconda packages are compiled for Unix-like environments. On Windows, run all commands inside **Windows Subsystem for Linux (WSL)**:

1. Open **PowerShell** as Administrator and install WSL with Ubuntu:

   ```powershell
   wsl --install
   ```

2. Restart your machine if prompted, launch **Ubuntu** from the Start menu, and update your package index:

   ```bash
   sudo apt update && sudo apt upgrade -y
   ```

#### macOS (Intel & Apple Silicon)

Use the built-in **Terminal** app (`Cmd + Space` → `Terminal`).

- **Note for Apple Silicon (`M1`/`M2`/`M3`/`M4`):** Some legacy Bioconda binaries are only compiled for `osx-64` (Intel) architecture. Ensure Rosetta 2 is installed (`softwareupdate --install-rosetta`) if you need to force `osx-64` emulation when creating the environment.

### 2. Install Miniconda

Run the installer script matching your system architecture inside your terminal (WSL Ubuntu on Windows, or Terminal on macOS).

**Linux / Windows (WSL2 x86_64):**

```bash
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
bash Miniconda3-latest-Linux-x86_64.sh
```

**macOS (Intel x86_64):**

```bash
curl -O https://repo.anaconda.com/miniconda/Miniconda3-latest-MacOSX-x86_64.sh
bash Miniconda3-latest-MacOSX-x86_64.sh
```

**macOS (Apple Silicon arm64):**

```bash
curl -O https://repo.anaconda.com/miniconda/Miniconda3-latest-MacOSX-arm64.sh
bash Miniconda3-latest-MacOSX-arm64.sh
```

Follow the prompts, accept the license terms, and type `yes` when asked to initialize Miniconda. Reload your shell configuration afterward:

```bash
source ~/.bashrc   # Linux / WSL
source ~/.zshrc    # macOS
```

### 3. Configure Conda Channels

Add `conda-forge` and `bioconda` in strict priority order so bioinformatics dependencies resolve cleanly:

```bash
conda config --add channels defaults
conda config --add channels bioconda
conda config --add channels conda-forge
conda config --set channel_priority strict
```

### 4. Create & Activate the `genomics` Environment

Create an isolated environment named `genomics` and install the core command-line suite used across the pipelines in this repository:

```bash
conda create -n genomics -y \
  blast \
  fastqc \
  fastx_toolkit \
  abyss \
  velvet \
  prokka \
  bwa \
  samtools \
  bcftools \
  salmon \
  kraken2 \
  bracken
```

**Optional — Apple Silicon macOS only:** If any legacy tool fails to resolve on `arm64`, create the environment with `CONDA_SUBDIR=osx-64 conda create -n genomics ...` and run `conda env config vars set CONDA_SUBDIR=osx-64` inside the active environment.

#### Activate the Environment

Before running any pipeline scripts or commands, activate the environment:

```bash
conda activate genomics
```

Verify that your terminal prompt prefix updates from `(base)` to `(genomics)` and confirm tool availability:

```bash
which blastn fastqc abyss-pe prokka
```

#### Deactivate When Finished

```bash
conda deactivate
```