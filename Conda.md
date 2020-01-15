# Making Conda Packages

REFERENCE: https://docs.conda.io/projects/conda-build/en/latest/user-guide/tutorials/build-pkgs.html


1) Package/ Rscript
2) meta.yaml
3) build.sh

Examples of compbio packages: https://github.com/ohsu-comp-bio/conda_recipes. 

You create a recipe which includes the build.sh and meta.yaml files. You can push those to the repo above or keep in the repo with your package. Then build the recipe, and push to https://anaconda.org/ohsu-comp-bio/dashboard


## The Files
_________


### build.sh


* $PREFIX is a conda reserved variable
* Make sure that the cp statement has the entire relative path to the script, using the base of the repo as the base (specified in git_url in meta.yaml)

```bash
#!/bin/bash
# Conda package build script


if [[ $target_platform =~ linux.* ]] || [[ $target_platform == win-32 ]] || [[ $target_platform == win-64 ]] || [[ $target_platform == osx-64 ]]; then
  export DISABLE_AUTOBREW=1
  mv DESCRIPTION DESCRIPTION.old
  grep -v '^Priority: ' DESCRIPTION.old > DESCRIPTION
  R CMD INSTALL --build .
else
  mkdir -p $PREFIX/lib/R/library/kbmtl
  mv * $PREFIX/lib/R/library/kbmtl
fi
```

build.sh can also be simply 
```bash
mkdir -p $PREFIX/bin
cp galaxy_tools/tcrSeq/remove.spikes/remove.spikes.R $PREFIX/bin`
```
### meta.yaml

* make sure the git_url is the same as if you were cloning it
* Not sure yet how to know exactly what R version is required. I tried 3.5.0 and it failed, so then did 3.4.1
* Can also use conda info to find out the requirements for the packages that your new package depends on. conda info bioconductor-shortread showed that I needed r 3.4.1 in order to use 1.36.0
* The test: section is optional, but is considered best practice. Works best if you use optparse or argparse command line arguments


```yaml
package:
  name: kbmtl
  version: "0.1.0"

source:
  git_url: https://github.com/patterja/kbmtl

requirements:
  build:
    - r

  run:
    - r

test:
  commands:

about:
  home: https://github.com/patterja/kbmtl
  summary: Kernalized Baysian Multi-task Transfer Learning from breast cancer cell lines
```

### bld.bat
I don't think this one is necessary but I'm including it because some packages have it

```
"%R%" CMD INSTALL --build .
IF %ERRORLEVEL% NEQ 0 exit 1
~
```

## Building
______________________________
_Must build in Linux64_
- Option 1: build in exacloud/exaclinical
- Option 2: build in Docker

### Run Docker container for building with linux64 


```bash
docker run -it continuumio/miniconda3
git clone https://github.com/patterja/conda_recipes

```


Install conda, anaconda-client in docker container
______________________________

### Install conda

```bash
conda install anaconda-client
conda install conda-build
```
### Build command

```bash
conda build .
anaconda upload âuser ohs-comp-bio
```
Will get a ton of output, but the final bit should be running the tests that you specified.
*Example Output

```
(base) patterja@MPBA855:~/Workspace/r-packages/kbmtl$ conda build .
No numpy version specified in conda_build_config.yaml.  Falling back to default numpy value of 1.11
WARNING:conda_build.metadata:No numpy version specified in conda_build_config.yaml.  Falling back to default numpy value of 1.11
Adding in variants from internal_defaults
...

# To have conda build upload to anaconda.org automatically, use
# $ conda config --set anaconda_upload yes

anaconda_upload is not set.  Not uploading wheels: []
####################################################################################
Resource usage summary:

Total time: 0:03:38.1
CPU usage: sys=0:00:00.3, user=0:00:01.3
Maximum memory usage observed: 71.2M
Total disk usage observed (not including envs): 1.2K

```


### Installing locally (if you want to test and do a manual install)
Do so by running 
```bash
conda install --use-local </path/to/package.tar.bz2>
/Users/patterja/miniconda3/conda-bld/osx-64/kbmtl-0.1.0-r36_0.tar.bz2
```

*Example Output*

```
(base) patterja@MPBA855:~/Workspace/r-packages/kbmtl$ conda install --use-local  /Users/patterja/miniconda3/conda-bld/osx-64/kbmtl-0.1.0-r36_0.tar.bz2

Downloading and Extracting Packages
kbmtl-0.1.0          | ################################################################################################## | 100%
Preparing transaction: done
Verifying transaction: done

```

The /path/to/package is output at the end of the build output. The full example for kbmtl is:
```
Using Anaconda API: https://api.anaconda.org
Using "ohsu-comp-bio" as upload username
Processing '/opt/conda/conda-bld/linux-64/kbmtl-0.1.0-r35_0.tar.bz2'
Detecting file type...
File type is "conda"
Extracting conda package attributes for upload
Creating package "kbmtl"
Creating release "0.1.0"
Uploading file "ohsu-comp-bio/kbmtl/0.1.0/linux-64/kbmtl-0.1.0-r35_0.tar.bz2"
 uploaded 56 of 56Kb: 100.00% ETA: 0.0 minutes
Upload complete
```

## Upload to anaconda ohsu-comp-bio
______________________________
Final step is to upload to the ohsu-comp-bio repo:


```bash 
anaconda upload --user ohsu-comp-bio <package.tar.bz2>

anaconda upload --user ohsu-comp-bio /opt/conda/conda-bld/linux-64/kbmtl-0.1.0-r35_0.tar.bz2

```




