RUM Installation Guide
======================

 <img style="float:right" src="http://www.cbil.upenn.edu/RUM/RUMPC2_small2.gif" class="float: right"></img>

System Requirements
-------------------

RUM should work anywhere you have Unix and Perl and can get the blat, bowtie and mdust binaries to execute, however we haven't tested it on every platform. There is a self-install script, described below, for the systems we have tested.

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

1. *Homo sapiens* (build hg19) (**human**)
2. *Homo sapiens* (build hg18) (**human**)
3. *Mus musculus* (build mm9) (**mouse**)
4. *Danio rerio* (build danRer7) (**zebrafish**)
5. *Drosophila melanogaster* (build dm3) (**fruit fly**)
6. *Anopheles gambiae* (build anoGam1) (**mosquito**)
7. *Caenorhabditis elegans* (build c36) (**nematode worm**)
8. *Saccharomyces cerevisiae* (build sacCer3) (**yeast**)
9. *Rattus norvegicus* (build m4) (**rat**)
10. *Sus scrofa* (build susScr2) (**pig**)
11. *Canis lupus familiaris* (build canFam2) (**dog**)
12. *Pan troglodytes* (build panTro2) (**chimpanzee**)
13. *Pongo pygmaeus abelii* (build ponAbe2) (**orangutan**)
14. *Macaca mulatta* (build rheMac2) (**rhesus monkey**)
15. *Gallus gallus* (build galGal3) (**chicken**)
16. *Plasmodium falciparum* (build 06-2010) (**malaria parasite**)
17. *Arabidopsis thaliana* (build TAIR10) (**arabadopsis**)

We will be expanding this list regularly. If you require a different organism, instructions are given below to build your own custom indexes. Or write us, we may be able to provide it.

Platform-Specific Notes
-----------------------


### 64-bit Linux

Make sure wget and gunzip are installed. You should be able to install either with the `rum_install` or by cloning the git repository.

### Mac OS X 10.5 and greater

You should be able to install either with the `rum_install` or by cloning the git repository.

### The Amazon Cloud

Check out a 64 bit machine with Linux, we have done most of our testing on Fedora (which you can find via the classic launch wizard under "community aims"). Check out a powerful machine, preferrably a High-Memory Quadruple Extra Large (m2.4xlarge 8 cores, 68.4 GB RAM). We recommend doing it as a spot request, with a max bid at least as high as the full instance price. You save a lot of money that way, with just a small risk of losing the machine before it finishes. We usually maintain machines for months like this (however, even if the machine is lost, the disk is not lost). Make sure wget and gunzip are installed. Attach a 1GB Volume to the machine and use the follownig script: http://itmat.rum.s3.amazonaws.com/rum_install_linux64.pl You simply run that script with one argument, the directory where RUM is to be installed. Install it to the 1GB attached volume, the default volume will probably be too small.

### Other Systems

RUM should work anywhere you have Unix and Perl and can get the blat, bowtie and mdust binaries to execute. You will probably need to run under the bash shell. On other systems you can use either the Linux or Mac installers and just replace those three binaries with ones that execute on your system (the mdust source is available here). Note: we haven't tested it on every platform.

Running Rum
===========

Please see the full user guide at http://www.cbil.upenn.edu/RUM/userguide.php.

Restrictions
============

RUM is freely available to academics and non-profit organizations. However since RUM uses BLAT, users from industry must first obtain a licence for BLAT from the Kent Informatics Website.

