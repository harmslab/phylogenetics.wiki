# Setting up Phylogenetics package

Though this package is very lightweight and simple, it uses specific tools that must be configured correctly before it can be used. These dependencies are not trivial to install, unfortunately. This guide will hopefully set you up with the environment necessary to do so.

## Installations:

It's important that the following executables are callable from any location for `phylogenetics` to work properly:

1. `blastp` and `blastn`
2. `cdhit`
3. `msaprobs`
4. `phyml`
5. `paml` (contains codeml and baseml)


### NCBI-BLAST+ application and BLAST legacy code.

The NCBI-BLAST+ application is used to BLAST remote NCBI servers and local databases. Install this application by downloading the latest release for your machine [here](ftp://ftp.ncbi.nlm.nih.gov/blast/executables/blast+/LATEST/). Download and unpack.

For parts of this package, you may also need the NCBI legacy code (particularly for clustering with CDHIT under a threshold of 0.4). You can download the code [here.](ftp://ftp.ncbi.nlm.nih.gov/blast/executables/release/LATEST/)

Export the path of both these software packages. 

### Cdhit

CDhit is used to remove redundancy in a set of sequences for the reconstruction calculation. It clusters sequences that wouldn't add much new information to the maximum likelihood calculation. 

TO install CDHIT, clone the repo [here](https://github.com/weizhongli/cdhit) and follow the simple instructions on this page (just `make` commands).

Export the path of to this installation in your `bashrc` file.  

Sometimes the default executable to run is `cd-hit` rather than `cdhit`. You may need to change this by changing the name of this executable to `cdhit`.

Also, for `cdhit` runs with thresholds < 0.4, you must also export the path to `psi-cd-hit.pl`. This is buried in `cdhit`. This should just include an extra directory, `psi-cd-hit`. 

### MSAProbs

MSAProbs is used in this package to build a multiple sequence alignment. Download, unpack, and install the latest release from [here](http://sourceforge.net/projects/msaprobs/). 

Export the path to the MSAProbs executable to your `bashrc`.

### PhyML

Get the latest, stable release from [here](https://github.com/stephaneguindon/phyml-downloads/releases). Download, unpack, and install Phyml. 

Export path to the `src` file in `bashrc` file. 

### PAML

Download the tarballed file [here](http://abacus.gene.ucl.ac.uk/software/paml.html#download) and follow the installation instructions for your operating system.  You can also `sudo apt install paml`.