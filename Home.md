Welcome to the `Monopogen` wiki!

This is a fork of the original [`Monopogen`](https://github.com/KChen-lab/Monopogen) which works with python (3.7+), and `samtools`, `vcftools`, and `bcftools`, as well as in the context of `Rocky8` (Linux) and macOS Sequoia with [`brew`](https://brew.sh). 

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
mamba install openjdk">=1.8.0" pandas">=1.2.3" numpy">1.19.5" scipy">=1.6.3" pillow">=8.2.0"
```

We need `pysam` too:

```
pip install pysam">=0.16.0"
```

We also want `samtools` and `bcftools`. 

> Note: `Monopogen` was written based on these specific versions of these two tools below. As there is a difference in flags between `samtools` 1.2 and the current version (1.20), we will use these specific versions so as not to cause problems downstream. Of course, `monopogen.py` needs to be adapted to work with these specific versions in the near future. 
> Disadvantage of using these older versions:
> * `index` is not implemented in `samtools v1.2` (`amtools-htslib-API: bam_index_build2() not yet implemented`)

```
mamba install bioconda::samtools==1.2 bioconda::bcftools==1.8 
```

Lastly, we make sure to get `tabix` and `bgzip` which are part of [`htslib`](http://www.htslib.org/download/).


```
mamba install bioconda::htslib==1.9
```

### Step 3: references

Lastly, `Monopogen` uses the human reference. To make the management of the reference more generic we make use of [`refgenie`](http://refgenie.databio.org/en/latest/). 

Let's install `refgenie` as per instructions detailed [here](http://refgenie.databio.org/en/latest/install/). 

```
pip install refgenie
```

See if your install worked by calling `refgenie -h` on the command line. If the refgenie executable in not in your `$PATH`, append this to your `.bashrc` or `.profile` on Linux (or `.bash_profile` on macOS):

```
export PATH=~/.local/bin:$PATH
```

**Initial configuration**
If you're using `refgenie` for the first time you'll need to initialize your _genome_folder_ and _configuration file_. Just select a folder where you want your genome assets to live, and then try:

```
refgenie init -c /path/to/genome_folder/genome_config.yaml
```

The `refgenie` commands all require knowing where this genome config file (`genome_config.yaml`) is. You can pass it on the command line all the time (using the `-c` parameter), but this gets old. An alternative is to set up the `$REFGENIE` environment variable like so:

```
export REFGENIE=/path/to/genome_config.yaml
```

`Refgenie` will automatically use the config file in this environmental variable if it exists. Add this to your `.bashr`c or `.profile` if you want it to persist for future command-line sessions. 

```
export REFGENIE=/path/to/genome_config.yaml
```

You can always specify `-c` if you want to override the value in the `$REFGENIE` variable on an ad-hoc basis.

**Listing assets**
Now you can use the `refgenie list` command to show local assets (which will be empty at first) or the `listr` command to show available remote assets:

```
refgenie list
refgenie listr
```

P**opulate some assets**
After installing `refgenie`, we have to make sure to install the human b38 `fasta`-data. So, we are going to populate your genome folder with a few assets. You can either pull existing assets or build your own. `Refgenie` will manage them the same way. 

```
refgenie pull hg38/fasta
```

