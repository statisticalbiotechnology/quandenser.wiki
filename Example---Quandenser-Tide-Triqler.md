An example run including downstream analysis with Triqler can be downloaded here: https://app.box.com/s/kp4219dc22l3gq27014nms8oco594c2i

## Prerequisites

- Quandenser: [Installation guide](Installation-guide)
- Crux toolkit: [Download](http://crux.ms/download.html)
  - [Windows install](http://crux.ms/tutorials/install.html#WINDOWS) (no need to install Thermo MSFileReader)
  - [OS X install](http://crux.ms/tutorials/install.html#OSX)
  - [Linux install](http://crux.ms/tutorials/install.html)
- Python 2 or 3: [Download and install Anaconda](https://www.anaconda.com/distribution/#download-section) or [Download and install stand alone Python](https://www.python.org/downloads/)
- [Triqler](https://github.com/statisticalbiotechnology/triqler): Install by running `pip install triqler` (for Anaconda, first [install pip](https://anaconda.org/anaconda/pip))

## Run example (Windows)

To run this example, follow the steps below:

0. these steps assume that both Quandenser and Crux are included in the [PATH environment variable](https://helpdeskgeek.com/windows-10/add-windows-path-environment-variable/), otherwise, run the commands from the respective installation directories
1. extract the zip files in the mzML folder, such that all the extracted mzML files are in the `mzML` folder.


## Run example (Linux)

To run this example, follow the steps below:

1. extract the zip files in the mzML folder, such that all the extracted mzML files are in the mzML folder.
2. execute `run.sh`, this runs Quandenser. You can verify that it succeeded if there is a file called `Quandenser_output/consensus_spectra/MaRaCluster.consensus.part1.ms2`.
3. execute `search.sh`, this searches and rescores the consensus spectra against the fasta database `iprg2016_with_labels.fasta`. You can verify that it succeeded if there is a file called `crux_output/percolator.target.psms.txt`.
4. execute `triqler.sh`, this converts the search results into an input file for Triqler and subsequently runs Triqler. You should now see the results in the files `proteins.<i>vs<j>.tsv` where the proteins are sorted by the probability of differential abundance.

## About the dataset

The dataset features spiked-in recombinant protein fragments (PrESTs) from the Human Proteome Atlas project in a background of E. Coli. There are 3 different samples, one with only poolA proteins, one with only poolB proteins and one with both poolA and poolB proteins. Each of the samples was run with 3 technical replicates, e.g. A1, A2 and A3. Note that the file naming does not correspond to the pool naming (`A<x>.mzML` -> poolB; `B<x>.mzML` -> poolA; `C<x>.mzML` -> poolA+poolB).

The dataset is described here in more detail: https://doi.org/10.1021/acs.jproteome.7b00899