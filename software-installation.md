# Installing software needed for the subject

> **Before you start**
> - Installing all R packages, Conda environments, and the HOMER `hg19` genome takes **a fair amount of time and several GB of disk space**. Please complete this setup *before* class so we can avoid troubleshooting during sessions.
> - **Windows users:** Most bioinformatics command-line tools (`samtools`, `STAR`, `RSEM`, `MACS3`, `HOMER`, etc.) do **not** run natively on Windows. Install [WSL2 with Ubuntu](https://learn.microsoft.com/en-us/windows/wsl/install) and follow the **Linux** instructions below inside your WSL2 terminal.
> - **Apple Silicon (M1/M2/M3/M4) macOS users:** Some Bioconda packages are only built for Intel (`osx-64`). Where noted below, you can create the environment in Rosetta 2 emulation mode by prefixing the command with `CONDA_SUBDIR=osx-64`.

---

## R and RStudio

The instructions to install R and RStudio can be found in [01-R-basics/01-Intro-R.Rmd](01-R-basics/01-Intro-R.Rmd).

### Linux / WSL2 system dependencies (Ubuntu)

Before installing R packages on Ubuntu (or WSL2), install the compilers and system libraries that packages such as `RCurl`, `Seurat`, `ComplexHeatmap`, and `biomaRt` need to compile from source:

```bash
sudo apt-get update
sudo apt-get install -y \
  build-essential cmake \
  libcurl4-openssl-dev libssl-dev libxml2-dev \
  libfontconfig1-dev libharfbuzz-dev libfribidi-dev libfreetype6-dev \
  libpng-dev libtiff5-dev libjpeg-dev \
  libhdf5-dev libglpk-dev
```

### Installing the required R packages

Once R is installed, install the packages needed for the course by running [install-R-packages.R](install-R-packages.R) from the repository root:

```bash
Rscript install-R-packages.R
```

Or from inside the RStudio Console (with the project open):

```r
source("install-R-packages.R")
```

---

## The Integrative Genomics Viewer (IGV)

There is a web version of IGV, but in my experience it does not work very well. I recommend installing the desktop version available here: <https://igv.org/download/html/oldtempfixForDownload.html> (or check the main [IGV downloads page](https://igv.org/doc/desktop/#DownloadPage) for the latest installer for your OS).

---

## Conda environments

Below you can find all the command-line tools needed for the practical exercises. We will use **Miniconda** (or, even better, **Miniforge**), a lightweight distribution of Conda that lets us create isolated environments for each module so package versions do not clash.

1. Install **Miniconda** following [these instructions](https://docs.anaconda.com/miniconda/install/) for your OS (alternatively, [Miniforge](https://conda-forge.org/download/) ships with `conda-forge` and the faster `mamba` solver preconfigured).
2. Restart your terminal after installation. If running `conda` says `command not found` (or `conda activate` fails), initialize your shell with `conda init` and open a new terminal window.

### Channels

Configure `conda-forge` and `bioconda` with strict channel priority. Note that `conda config --add` places each newly added channel at the **top** of the list, so add `bioconda` first and `conda-forge` second (this follows Bioconda's official recommendation):

```bash
conda config --add channels bioconda
conda config --add channels conda-forge
conda config --set channel_priority strict
```

### Tip: install each environment in a single command

Running one `conda create` command with all packages listed at once is much faster and avoids dependency conflicts compared to running several `conda install` commands one by one.

> **Note about the `.yml` fallback files:** The files in `conda-envs/` were exported on Linux and contain Linux-specific build strings and a hardcoded `prefix`, so `conda env create -f ...yml` may fail on macOS or Windows. They are mainly intended as a Linux fallback/reference.

---

### `rna-seq-env` environment

Create the environment and install all packages in one step:

```bash
conda create -n rna-seq-env -c conda-forge -c bioconda \
  samtools fastqc trim-galore multiqc rsem star qualimap
```

*Apple Silicon (M1/M2/M3/M4) note:* `rsem` (and sometimes other older tools) may not be available as native `osx-arm64` builds. If the command above fails on an Apple Silicon Mac, try creating the environment under Rosetta 2:

```bash
CONDA_SUBDIR=osx-64 conda create -n rna-seq-env -c conda-forge -c bioconda \
  samtools fastqc trim-galore multiqc rsem star qualimap
```

Verify the installation:

```bash
conda activate rna-seq-env
samtools --version | head -n 1
fastqc --version
trim_galore --version | head -n 2
multiqc --version
rsem-calculate-expression --version
STAR --version
qualimap --help | head -n 2
conda deactivate
```

Linux `.yml` fallback (run from the repository root):

```bash
conda env create -f conda-envs/rna-seq-env.yml
```

---

### `sra-tools-env` environment

Make sure that the `sra-tools` version you install is **v3.1.1 or newer**:

```bash
conda create -n sra-tools-env -c conda-forge -c bioconda \
  sra-tools python pandas
```

Verify the installation:

```bash
conda activate sra-tools-env
fasterq-dump --version
python3 --version
conda deactivate
```

Linux `.yml` fallback (run from the repository root — note that this `.yml` does not include `python` or `pandas`, so install them separately if you use it):

```bash
conda env create -f conda-envs/sra-tools-env.yml
```

---

### `atac-seq-env` environment

Create the environment and install all packages in one step:

```bash
conda create -n atac-seq-env -c conda-forge -c bioconda \
  samtools macs3 multiqc picard deeptools subread homer
```

*Apple Silicon note:* If any package lacks an `osx-arm64` build on your Mac, prefix the command with `CONDA_SUBDIR=osx-64` (note that `picard` is platform-independent Java and works natively).

Verify the installation:

```bash
conda activate atac-seq-env
samtools --version | head -n 1
macs3 --version
multiqc --version
picard ViewSam --version
plotProfile --version
featureCounts -v
findMotifsGenome.pl 2>&1 | head -n 3
conda deactivate
```

Linux `.yml` fallback (run from the repository root):

```bash
conda env create -f conda-envs/atac-seq-env.yml
```

#### Installing the `hg19` genome for `HOMER`

When running `HOMER`, you will likely need the `hg19` genome installed locally. Try running the exercise first; if it raises an error saying `hg19` is missing, activate `atac-seq-env` and run:

```bash
conda activate atac-seq-env
perl "$CONDA_PREFIX/share/homer/configureHomer.pl" -install hg19
conda deactivate
```

*(Using `$CONDA_PREFIX` automatically points to your active Conda environment—no manual path editing needed. This download can take several minutes and uses a few GB of disk space.)*
