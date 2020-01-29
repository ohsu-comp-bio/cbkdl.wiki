## Drug Prediction Report
The [drug prediction report](https://github.com/ohsu-comp-bio/compbio-galaxy-wrappers/tree/master/drug_prediction_report) uses LaTex to generate PDF reports. Installation of the necessary dependencies is tricky with conda alone.

The R TinyTeX package is a two-step installation. Conda can install the basic package, but the developers of the conda recipe intentionally leave out the "second-step" since it is not required in all cases. See [this](https://github.com/conda-forge/r-tinytex-feedstock/issues/5). Some people commenting on this thread indicate a solution would be to install `texlive-core` using conda. However, that conda package is also incomplete in automatically installing all dependencies (see [here](https://github.com/conda-forge/texlive-core-feedstock/issues/19)).

Long story short, the below steps are the best we can do besides trying to rebuild a very complex conda package.

**Instructions**

Set up variables if desired.
```
conda_home="/path/to/conda/installation"
env_name="name_of_env"
```

Create conda environment
```
${conda_home}/bin/conda create -y --quiet --override-channels --channel iuc --channel conda-forge --channel bioconda --channel defaults --channel ipyrad --channel aroth85 --channel r --channel ohsu-comp-bio --channel pstey --name ${env_name} r-base=3.6.1 pandoc=2.9.1.1 r-knitr=1.26 r-reshape2=1.4.3 r-rmarkdown=2.0 r-ggplot2=3.2.1 perl=5.26.2
```
Alternatively, galaxy can create the environment for you; however, perl will need to be added to galaxy wrapper requirements. Run the next set of commands as the galaxy user with the environment activated.
```
# Activate the environment
source ${conda_home}/bin/activate $env_name
```

TinyTeX installation uses the HOME variable to define the installation location; while there is a `dir` argument, it does not properly install. Also note, the installation will complain about an error (although I can’t find one in the logs). However, the installation is complete enough for creating our reports
```
export HOME="${conda_home}/envs/${env_name}"
Rscript -e "tinytex::install_tinytex()"
```