## Installation guide

* [Prerequisites](#prerequisites)
* [Install SQANTI-SIM](#installation)

## <a name="prerequisites"></a>Prerequisites

Following dependencies are required for running *SQANTI-SIM*:

#### Python packages

![python](https://img.shields.io/badge/python-3.7-blue)
* bcbio-gff (Tested with version 0.7.0)
* bx-python (Tested with version 0.9.0)
* BioPython (Tested with version 1.81)
* numpy (Tested with version 1.24.3)
* pandas (Tested with version 2.0.1)
* pybedtools (Tested with version 0.9.0)
* scipy (Tested with version 1.10.1)
* tqdm (Tested with version 4.65.0)

#### R packages

![R](https://img.shields.io/badge/R-4.1.2-blue)
* [polyester](https://github.com/alyssafrazee/polyester) (Tested with version 1.34.0)
* dplyr (Tested with version 2.3.2)
* ggplot2 (Tested with version 3.4.2)
* ggpubr (Tested with version 0.6.0)
* tidyr (Tested with version 1.3.0)
* DT (Tested with version 0.28)
* fmsb (Tested with version 0.7.5)
* griExtra (Tested with version 2.3)
* knitr (Tested with version 1.43)
* rmarkdown (Tested with version 2.21)

#### External programs and scripts

* [Minimap2](https://github.com/lh3/minimap2) (Tested with version 2.26)
* [STAR](https://github.com/alexdobin/STAR) (Tested with version 2.7.10b)
* [cDNA_Cupcake](https://github.com/Magdoll/cDNA_Cupcake) (Tested with version 29.0.0)
* [GffRead](https://github.com/gpertea/gffread) (Tested with version 0.12.7)
* [IsoSeqSim](https://github.com/yunhaowang/IsoSeqSim) (Tested with version 0.2)
* [NanoSim requirements](https://github.com/bcgsc/NanoSim) (Tested with version 3.1.0)
* [PBSIM3](https://github.com/yukiteruono/pbsim3) (Tested with version 3.0.0)
* [SQANTI3 requirements](https://github.com/ConesaLab/SQANTI3) (Tested with version 5.1.2)

SQANTI-SIM has been tested on python 3.10.11 and R 4.2.3. You can check your python and R versions by:

```
python --version
# Python 3.10.11
R --version
# R version 4.2.3
```

## <a name="installation"></a>Install SQANTI-SIM

The recommended way to install all SQANTI-SIM dependencies is via Anaconda. [Here](https://docs.anaconda.com/anaconda/install/) is an explanation of how to install Anaconda. Please follow the steps below to avoid errors during installation.

#### 1. Install and update Anaconda

To install SQANTI-SIM and its dependencies, we recommend using Anaconda. If you don't have Anaconda installed, please refer to its [documentation](https://docs.anaconda.com/anaconda/install/).

```
export PATH=$HOME/anacondaPy37/bin:$PATH
conda -V
conda update conda
```

#### 2. Download and set up SQANTI-SIM

Clone the [GitHub repository](https://github.com/ConesaLab/SQANTI-SIM) and create the conda environment with the dependencies.

```
git clone https://github.com/ConesaLab/SQANTI-SIM
cd SQANTI-SIM
conda env create -f SQANTI-SIM.conda_env.yml
conda activate SQANTI-SIM.env
```

#### 3. Install cDNA_Cupcake

SQANTI-SIM makes use of cDNA_Cupcake, which cannot be automatically installed with Anaconda. If you don't have [cDNA_Cupcake](https://github.com/Magdoll/cDNA_Cupcake) installed, first activate the SQANTI-SIM environment and then execute the following commands:

```
(SQANTI-SIM.env)$ git clone https://github.com/Magdoll/cDNA_Cupcake.git
(SQANTI-SIM.env)$ cd cDNA_Cupcake
(SQANTI-SIM.env)$ python setup.py build
(SQANTI-SIM.env)$ python setup.py install
(SQANTI-SIM.env)$ export PYTHONPATH=$PYTHONPATH:<path_to>/cDNA_Cupcake/sequence/
(SQANTI-SIM.env)$ export PYTHONPATH=$PYTHONPATH:<path_to>/cDNA_Cupcake/
```

After this, SQANTI-SIM is ready to use. To use SQANTI-SIM, just run the scripts directly; it does not require installation for itself. You can check whether the setup is complete by:

```
(SQANTI-SIM.env)$ python sqanti-sim.py

# [SQANTI-SIM] usage: python sqanti-sim.py <mode> --help
# [SQANTI-SIM] modes: classif, design, sim, full-sim, eval
```

#### 4. Install pbsim3

To install pbsim3, a simulation software for generating PacBio sequencing data, follow these steps:

```bash
git clone https://github.com/yukiteruono/pbsim3.git
cd pbsim3
./configure; make; make install
```
