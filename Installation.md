RUM Installation Guide
======================

 <img style="float:right" src="http://www.cbil.upenn.edu/RUM/RUMPC2_small2.gif" class="float: right"></img>

System Requirements
-------------------

RUM should work anywhere you have most of the standard Unix command-line tools, Perl, and can get the blat, bowtie and mdust binaries to execute; however we haven't tested it on every platform. There is a self-install script, described below, for the systems we have tested.

Unless you have a relatively small genome, then you'll probably need a 64 bit machine. For the human or mouse genome this will definitely be necessary. For a lane of 20 million 100 bp reads, paired-end, expect to use about 100-200 GB disk space.

Installing RUM
--------------

The new recommended way to install RUM is to use the standard Perl
module installation process:

```sh
perl Makefile.PL
make
make test # (optional, takes a couple minutes)
make install # (may need sudo)
```

You should also be able to install RUM in a non-standard location by
passing a `PREFIX=/some/path` option to the `perl Makefile.PL step`,
but if you do that you'll need to modify your PERL5LIB so that perl
can find the RUM libraries. Installing it in a system location is
easiest.

Installing Indexes
------------------

Then you should use the `rum_indexes` program to install one or more
indexes. By default it will install indexes in the location where you
installed RUM itself, but you can use the `--prefix` option to tell it
to install indexes somewhere else:

```sh
# Install them where you installed rum
rum_indexes

# Install them in ~/rum-indexes
rum_indexes --prefix ~/rum-indexes
```

Note that you will need a lot of available disk space in order to
install indexes.


Running From Git
----------------

You can also install RUM by simply cloning the [git
repository](https://github.com/PGFI/rum) and installing the indexes as
described above.

Platform-Specific Notes
-----------------------

### 64-bit Linux, Mac OS X >= 10.5

Make sure wget and gunzip are installed. You should be able to install either with the `rum_install` or by cloning the git repository.

### The Amazon Cloud

Check out a 64 bit machine with Linux, we have done most of our testing on Fedora (which you can find via the classic launch wizard under "community aims"). Check out a powerful machine, preferably a High-Memory Quadruple Extra Large (m2.4xlarge 8 cores, 68.4 GB RAM). We recommend doing it as a spot request, with a max bid at least as high as the full instance price. You save a lot of money that way, with just a small risk of losing the machine before it finishes. We usually maintain machines for months like this (however, even if the machine is lost, the disk is not lost). Make sure wget and gunzip are installed. Attach a 1GB Volume to the machine and use the following script: http://itmat.rum.s3.amazonaws.com/rum_install_linux64.pl You simply run that script with one argument, the directory where RUM is to be installed. Install it to the 1GB attached volume, the default volume will probably be too small.

### Other Systems

RUM should work anywhere you have Unix and Perl and can get the blat, bowtie and mdust binaries to execute. You will probably need to run under the bash shell. On other systems you can use either the Linux or Mac installers and just replace those three binaries with ones that execute on your system (the mdust source is available here). Note: we haven't tested it on every platform.

Running Rum
===========

Please see the full user guide at http://www.cbil.upenn.edu/RUM/userguide.php.

Restrictions
============

RUM is freely available to academics and non-profit organizations. However since RUM uses BLAT, users from industry must first obtain a license for BLAT from the Kent Informatics Website.

