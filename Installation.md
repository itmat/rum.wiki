RUM User Guide
=============

 <img style="float:right" src="http://www.cbil.upenn.edu/RUM/RUMPC2_small2.gif" class="float: right"></img>

RUM is an alignment, junction calling, and feature quantification
pipeline specifically designed for Illumina RNA-Seq data.

*RUM can also be used effectively for DNA sequencing (e.g. ChIP-Seq) and microarray probe mapping.*
  
*RUM also has a strand specific mode.*
      
*RUM is highly configurable, however it does not require fussing over options, the defaults generally give good results.*


Publication
-----------

[Comparative Analysis of RNA-Seq Alignment Algorithms and the RNA-Seq
Unified Mapper (RUM)](http://www.ncbi.nlm.nih.gov/pubmed/21775302?dopt=Abstract) Gregory R. Grant, Michael H. Farkas, Angel
Pizarro, Nicholas Lahens, Jonathan Schug, Brian Brunk, Christian
J. Stoeckert Jr, John B. Hogenesch and Eric A. Pierce.

Restrictions
------------

RUM is freely available to academics and non-profit organizations. However since RUM uses BLAT, users from industry must first obtain a licence for BLAT from the Kent Informatics Website.

System Requirements
-------------------

RUM should work anywhere you have Unix and Perl and can get the blat, bowtie and mdust binaries to execute, however we haven't tested it on every platform. The installation section below has installer scripts for the systems we have tested.

Unless you have a relatively small genome, then you'll probably need a 64 bit machine. Definitely for the human or mouse genome this will be necessary. For a lane of 20 million 100 bp reads, paired-end, expect to use about 100-200 Gb disk space.

Installing RUM
--------------

**Current Version**: v1.10, released Jan 10th, 2012

[RUM release history](http://www.cbil.upenn.edu/RUM/versions.php) 

### Self-Install Script

RUM has a self-install script that should work for most 64 bit Linux and Mac platforms. Simply download the [rum_install](https://github.com/downloads/PGFI/rum/rum_install) script and run it, providing a single command line argument: the directory where you want to install the RUM pipeline and indexes. After RUM installs itself, it will prompt you to install some indexes. You can install indexes one at a time by entering a number of an index to install. Enter 'q' or hit CTRL-C to quit.

**Note**: If you are going to make your own indexes, or are just updating the scripts, then you can skip the index installation step by just just hitting 'q' when prompted for an index to install. You can always install more indexes later by running `rum_indexes`, which is the `bin` directory. Please run `rum_indexes -h` to learn how to use it.

### From Git

You can also install RUM by simply cloning the [git repository](https://github.com/PGFI/rum). If you use this method, you will need to install indexes using `rum_indexes`.

Indexes
-------

Once you have RUM installed you can use the `rum_indexes` tool to list, install, and remove indexes. Please run `rum_indexes -h` to learn how to use it. At the moment the following indexes are available:

* Homo sapiens  (build hg19) (human)
* Homo sapiens  (build hg18) (human)
* Pan troglodytes (build panTro2) (chimpanzee)
* Pongo pygmaeus abelii (build ponAbe2) (orangutan)
* Macaca mulatta (build rheMac2) (rhesus monkey)
* Mus musculus (build mm9) (mouse)
* Rattus norvegicus (build m4) (rat)
* Danio rerio (build danRef7) (zebrafish)
* Caenorhabditis elegans (build c36) (nematode worm)
* Drosophila melanogaster (build dm3) (fruit fly)
* Anopheles gambiae (build anoGam1) (mosquito)
* Plasmodium falciparum (build 06-2010) (malaria parasite)
* Saccharomyces cerevisiae (build sacCer3) (yeast)
* Sus scrofa (build susScr2) (pig)
* Canis lupus familiaris (build canFam2) (dog)
* Gallus gallus (build galGal3) (chicken)
* Arabidopsis thaliana (build TAIR10) (arabidopsis plant) 

We will be expanding this list regularly. If you require a different organism, instructions are given below to build your own custom indexes. Or write us, we may be able to provide it.

Platform-Specific Notes
-----------------------


### 64-bit Linux
<img src="http://www.cbil.upenn.edu/RUM/linux_icon.jpg" style="float: left"></img>

Make sure wget and gunzip are installed. You should be able to install either with the `rum_install` or by cloning the git repository.

<br clear="all"/>

### Mac OS X 10.5 and greater
<img src="http://www.cbil.upenn.edu/RUM/leopard_icon.jpg" style="float: left"></img>

You should be able to install either with the `rum_install` or by cloning the git repository.

<br clear="all"/>



### The Amazon Cloud
<img src="http://www.cbil.upenn.edu/RUM/rumaws_icon.jpg" style="float: left"></img>

Check out a 64 bit machine with Linux, we have done most of our testing on Fedora (which you can find via the classic launch wizard under "community aims"). Check out a powerful machine, preferrably a High-Memory Quadruple Extra Large (m2.4xlarge 8 cores, 68.4 GB RAM). We recommend doing it as a spot request, with a max bid at least as high as the full instance price. You save a lot of money that way, with just a small risk of losing the machine before it finishes. We usually maintain machines for months like this (however, even if the machine is lost, the disk is not lost). Make sure wget and gunzip are installed. Attach a 1GB Volume to the machine and use the follownig script: http://itmat.rum.s3.amazonaws.com/rum_install_linux64.pl You simply run that script with one argument, the directory where RUM is to be installed. Install it to the 1GB attached volume, the default volume will probably be too small.

### Other Systems

RUM should work anywhere you have Unix and Perl and can get the blat, bowtie and mdust binaries to execute. You will probably need to run under the bash shell. On other systems you can use either the Linux or Mac installers and just replace those three binaries with ones that execute on your system (the mdust source is available here). Note: we haven't tested it on every platform.

TODO: Add notes about supported platforms, running RUM, output files, indexes, contact, and credits.
