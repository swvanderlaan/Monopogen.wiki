Welcome to the `Monopogen` wiki!

This is a fork of the original [`Monopogen`](https://github.com/KChen-lab/Monopogen) which works with newer version of python (3.9+), and `samtools`, `vcftools`, and `bcftools`, as well as in the context of `Rocky8` (Linux) and macOS Sequoia with [`brew`](https://brew.sh). 

## Installation

### macOS

When you use macOS you can use `brew` to install missing packages. 

Here, we make sure to have `gzip` through `brew`.

```
brew install gzip
```


### Rocky8

You probably have no admin rights on a HPC, so nothing to report here.



### Step 1: install R

**On Rocky8**


```
cd /path_to_software
mkdir -v R-4.4.1 # (currently the latest version)
mkdir -v tmp
cd /tmp
wget http://cran-mirror.cs.uu.nl/src/base/R-3/R-4.4.1.tar.gz
tar -zxvf R-4.4.1.tar.gz
cd R-4.4.1
./configure --prefix=/path_to_software/R-4.4.1 --enable-java=no
make
make install
```

**On macOS Sequoia with `brew`**

Make sure to get the binary version of `r` instead of building it from sources - these prevents a lot of [issues](https://stackoverflow.com/questions/51289395/installing-packages-in-r-by-using-binary-instead-of-source-files-how-to-change) down the road.

```
brew install --cask r
```


**Installation R packages**

Next, install some R packages:

```
install.packages("e1071")
install.packages("ggplot2")
install.packages("data.table")
```

### Step 2: create monopogen environment

We have `mambaforge3` installed on our cluster (and macOS Sequoia), so:

First, we create an environment.

```
mamba create --name monopogen python=3.9
```

Next, we activate it.

```
mamba activate monopogen 
```

Now, we're ready to install some packages.

```
mamba install openjdk pandas polars numpy scipy pillow
```

We need `pysam` too:

```
mamba install bioconda::pysam
```

We also want `samtools`, `bcftools`, and `vcftools`.

```
mamba install bioconda::samtools
mamba install bioconda::vcftools
```

We also need `bcftools`, but for some reason this may cause an error when using [`bioconda`](https://github.com/samtools/bcftools/issues/1698). So, let's do it this way:

```
mamba install bcftools -c conda-forge
```

Lastly, we make sure to get `tabix` and `bgzip` which are part of [`htslib`](http://www.htslib.org/download/).


```
mamba install bioconda::htslib
```
