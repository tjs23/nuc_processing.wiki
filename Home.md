# NucProcess

## Installation

NucProcess does not require and special installation and may be run directly from
its download location (e.g. after cloning the GitHub repository), though all the component files must reside in the same directory.

This software uses Python version 2 or 3 and requires that the [NumPy](http://www.numpy.org/) 
package is installed and available to the Python version that runs
NucProcess.

Numpy is available in bundled Python packages like Anaconda or Canopy,
in most Linux distributions' package managers or can be installed on most
UNIX-like systems using pip:

`pip install numpy`


## Basic operation

To run NucProcess issue the _nuc_process_ command with the command line options
described below. The options _-i_ (input [FASTQ files](https://en.wikipedia.org/wiki/FASTQ_format)) and _-g_ (genome reference)
are mandatory, though its is usual to also use _-re1_ (primary restriction enzyme.
Default is MboI), _-o_ (root name of output files) and _-re2_ (secondary restriction
enzyme in double-digest experiments).

Typical first-time use, which creates a genome index and RE-digest files:

`nuc_process  -f /chromosomes/*.fa -o CELL_1 -v -a -k -re1 MboI -re2 AluI -s 150-2000 -n 12 -g /genome/GENOME_BUILD -i /data/SEQUENCING_DATA_r_?.fq`

Typical use thereafter:

`nuc_process -o CELL_1 -v -a -k -re1 MboI -re2 AluI -s 150-2000 -n 8 -g /genome/GENOME_BUILD -i /data/SEQUENCING_DATA_r_?.fq`

The _nuc_contact_map_ command takes the contact data from NCC format files to
make all-chromosome contact map graphics in SVG format. This is automatically
run on the main output of NucProcess, but can be run as required on any NCC
format file.

The _nuc_contact_probability_ command takes the contact data from one or more
NCC format files to create log plots of contact probability versus sequence
separation for intra chromosomal contacts.

## Versions

There are two main versions of NucProcess, a stable release that corresponds to the primary publications and a development version where new features are being added and tested. We recommend using the stable release under normal circumstances.

The current stable version is available here: [Release 1.0](https://github.com/tjs23/nuc_processing/tree/release_1.0)

The development version is available here: [Development master](https://github.com/tjs23/nuc_processing)  

## Citations

If you use NucProcess in published work, please cite the following reference:

  Stevens et al. Nature. 2017 Apr 6;544(7648):59-64 [PMID:28289288](https://www.ncbi.nlm.nih.gov/pubmed/28289288)

## Licensing

NucProcess is licensed under [GNU Lesser General Public License v3.0](https://github.com/tjs23/nuc_processing/blob/release_1.0/COPYING.LESSER)
