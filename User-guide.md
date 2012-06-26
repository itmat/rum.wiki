Setting Up and Running RUM
==========================

 <img style="float:right" src="http://www.cbil.upenn.edu/RUM/RUMPC2_small2.gif" class="float: right"></img>

**RUM is an alignment, junction calling, and feature quantification
  pipeline specifically designed for Illumina RNA-Seq data.**

*RUM can also be used effectively for DNA sequencing (e.g. ChIP-Seq)
and microarray probe mapping.*

*RUM also has a strand specific mode.*

*RUM is highly configurable, however it does not require fussing over
options, the defaults generally give good results.*

Publication
-----------

[Comparative Analysis of RNA-Seq Alignment Algorithms and the RNA-Seq Unified Mapper (RUM)](http://www.ncbi.nlm.nih.gov/pubmed/21775302?dopt=Abstract) Gregory R. Grant, Michael H. Farkas, Angel Pizarro, Nicholas Lahens, Jonathan Schug, Brian Brunk, Christian J. Stoeckert Jr, John B. Hogenesch and Eric A. Pierce.

Restrictions
------------

RUM is freely available to academics and non-profit
organizations. However since RUM uses BLAT, users from industry must
first obtain a licence for BLAT from the Kent Informatics Website.

System Requirements
-------------------

RUM should work anywhere you have most of the standard Unix
command-line tools, Perl, and can get the blat, bowtie and mdust
binaries to execute; however we haven't tested it on every
platform. Unless you have a relatively small genome, then you'll
probably need a 64 bit machine. For the human or mouse genome this
will definitely be necessary. For a lane of 20 million 100 bp reads,
paired-end, expect to use about 100-200 GB disk space.

### Third-Party Perl Modules

#### Autodie

You will now need the `autodie` Perl module. If you are using perl >=
5.10, this should already be installed. If not, you may neet to
install it. You should be able to install it very quickly by running:

```sh
cpan -i autodie
```

#### Log::Log4perl

Log::Log4perl is recommended, but not required. You should be able to
install it by running:

```sh
cpan -i Log::Log4perl
```

If you have Log::Log4perl, you will be able to control logging output
by modifying the `conf/rum_logging.conf` file in the RUM
distribution. See http://mschilli.github.com/log4perl/ for more
information.

Installing RUM
--------------

We recommend that you download the latest release from
https://github.com/PGFI/rum/downloads. If you need the latest
development version, you can fork the repository from
https://github.com/PGFI/rum.

The new recommended way to install RUM is to use the standard Perl
module installation process:

```sh
# Assuming that you are in the root directory of RUM
perl Makefile.PL
make
make test # (optional, takes a couple minutes)
```

If you wish to install RUM system wide:

```sh
make install # (may need sudo)
```

You can also install RUM system wide in a non-standard location  by
passing a `INSTALL_BASE=/some/path` option to the `perl Makefile.PL`.
RUM should automatically find all of its perl modules if you
install it in this manner.

```
perl Makefile.PL INSTALL_BASE=/some/path
```

_Note:_ Perl 5.8.x does not recognize the `INSTALL_BASE` option.
In this case, it is better to put the source distribution in the
desired installation directory, followed by `perl Makefile.PL && make`.
This will set the proper include paths for RUM libraries and scripts.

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

At the moment the following indexes are available:

* _Homo sapiens_ (build hg19) (**human**)
* _Homo sapiens_ (build hg18) (**human**)
* _Mus musculus_ (build mm9) (**mouse**)
* _Danio rerio_ (build danRer7) (**zebrafish**)
* _Drosophila melanogaster_ (build dm3) (**fruit fly**)
* _Anopheles gambiae_ (build anoGam1) (**mosquito**)
* _Caenorhabditis elegans_ (build c36) (**nematode worm**)
* _Saccharomyces cerevisiae_ (build sacCer3) (**yeast**)
* _Rattus norvegicus_ (build m4) (**rat**)
* _Sus scrofa_ (build susScr2) (**pig**)
* _Canis lupus familiaris_ (build canFam2) (**dog**)
* _Pan troglodytes_ (build panTro2) (**chimpanzee**)
* _Pongo pygmaeus abelii_ (build ponAbe2) (**orangutan**)
* _Macaca mulatta_ (build rheMac2) (**rhesus monkey**)
* _Gallus gallus_ (build galGal3) (**chicken**)
* _Plasmodium falciparum_ (build 06-2010) (**malaria parasite**)
* _Arabidopsis thaliana_ (build TAIR10) (**arabadopsis**)

We will be expanding this list regularly. If you require a different
organism, instructions are given
[here](https://github.com/PGFI/rum/blob/master/doc/indexing.pod) to
build your own custom indexes. Or write us, we may be able to provide
it.

The RUM pipeline
----------------

RUM is an alignment pipeline that maps reads in three phases. First it
maps against the genome using Bowtie, then it maps against a
transcriptome database using Bowtie, then it maps against the genome
using Blat. The information from the three mappings is merged into one
mapping. This leverages the advantages of both genome and
transcriptome mapping as well as combining the speed of Bowtie with
the sensitivity and flexibility of Blat.

Coverage plots are generated, normalized intensities for genes,
introns and exons are generated, and files describing the junctions
are generated. Files are also generated that have the alignment for
each read, one per line, in RUM and SAM format. These output files are
described in more detail below.

![RUM workflow](http://www.cbil.upenn.edu/RUM/workflow_new1_noicon_small.jpg)


Running RUM
-----------

After you've installed RUM and one or more indexes, please run
`rum_runner help` to see usage information. Please also see the [main
user guide](http://www.cbil.upenn.edu/RUM/userguide.php) for an
explanation of the pipeline and the output files.

We assume you installed to a directory named "rum" and your data is in
a dicretory called "data/Lane1". The names of these directories is not
important, but if you have multiple lanes, each must go in its own
directory. For single end data execute the command shown below. The
reads files can be fasta or fastq.

```sh
$RUM_HOME/bin/rum_runner align
    --index $RUM_INDEXES/ORGANISM \
    --output-dir data/Lane1       \
    --name Lane1                  \
    data/Lane1/reads.txt
```

For paired-end run as follows

```sh
$RUM_HOME/bin/rum_runner align
    --index $RUM_INDEXES/ORGANISM \
    --output-dir data/Lane1       \
    --name Lane1                  \
    data/Lane1/forwardreads.txt data/Lane1/reversereads.txt
```

Change "ORGANISM" to your specific organism. Note that you'll need an
index corresponding to that organism. You can find more information
about installing indexes above. 

This will run it in one piece. To parallelize, you must be on a
machine with multiple cores or access to cluster nodes via 'qsub'. If
so, then you can raise the fourth parameter to be larger than one.

Unless you have processors or nodes left over, you should wait until
it's completely done running one lane before doing another, each lane
can take many hours.

The `--name Lane1` argument is a name that you might want to change to
be more descriptive, however it must be all letters, numbers, dashes,
underscores, periods, nothing else.

Job status
----------

After you start a job, you can check on its status by running

```sh
$RUM_HOME/bin/rum_runner status -o OUTPUT_DIR
```

This will print a short report showing which steps of the pipeline
have been completed. Please see `rum_runner help status` for more
information.

Killing a job
-------------

If you need to kill a job for some reason, use

```sh
$RUM_HOME/bin/rum_runner kill -o OUTPUT_DIR
```

Please see `rum_runner help kill` for more information.

Cleaning up
-----------

By default, RUM should remove all of the intermediate and temporary
files it creates. However, if it encounters any errors during the run,
it may leave some files around in order to help with debugging. To
clean those files up, you can run

```sh
$RUM_HOME/bin/rum_runner clean -o OUTPUT_DIR
```

Please see `rum_runner help clean` for more information.

Getting help
------------

You can get the full usage information for RUM by running

```sh
$RUM_HOME/rum_runner help
```

Output files
------------

A number of files of interest will be created, those are described
below. In order to understand these files note that there are three
kinds of reads:

* Those that align to a unique location (unique mappers)
* Those that align to multiple locations (non-unique mappers)
*  Those that don't align anywhere (non-mappers). 

### feature_quantifications_NAME

This file gives the counts and normalized counts for all features
(transcripts, exons, introns). A 'min' and 'max' value is given, the
'min' value is based on the unique mappers only, the 'max' value is
based on all mappers. The value is the number of fragments mapping to
that feature divided by the length of the feature, by the number of
reads that aligned, and by 109 (the so-called the 'RPKM' value). So as
long as differential expression is reasonably well balanced between
two samples, it should be meaningful to compare the RPKM values across
them, even if there are different numbers of reads for each
sample. Normalized intensities between different features of the same
sample are also comparable, even if they have different lengths.

### RUM_Unique.cov, RUM_NU.cov

These are called coverage files -- strictly speaking they are bedgraph
files. These give the depth of coverage at every location. These files
are in zero-based start, one-based end coordinates so that it can be
directly uploaded to the ucsc genome browser. UCSC accepts compressed
files (zip and gzip), so you should probably compress all files before
uploading, as they will upload faster. Note that files might be too
big to upload even compressed - in this case you should use the
"BigWig" format so that the file stays on your server and the browser
only downloads what it needs in real time.

### RUM_Unique, RUM_NU

The unique and non-unique mappers, respectively.  These two files each
give one alignment per line. Forward and reverse reads are merged into
one line if their alignment overlaps, and their ID is given as a
regular integer. Otherwise they are given in separate lines with the
forward read ID indicated with an 'a' and the reverse read ID with a
'b'. The forward read always comes first, even if it maps downstream
of the reverse. Each line has five fields:

1. The sequence number
2. Chromosome
3. Spans of the alignment in genome coordinates
4. Strand ("+" or "-")
5. The sequence of the alignment
   * All sequence is plus strand
   * Sequence has a colon ":" where there is a junction
   * Sequence has a +XXX+ if XXX is an insertion, e.g. +AG+ means AG
     inserted in the sequenced genome w.r.t. the reference

### RUM.sam

All alignments in SAM format. This one file has all the information
contained in RUM_Unique and RUM_NU and the original reads files
(including quality scores if those are provided). The folowing tags
are used:

* IH:i:N means the read aligns to N locations
* HI:i:N is the N-th alignment for this read
* XO:A:F means the forward and reverse reads do not overlap
* XO:A:T means the forward and reverse reads do overlap, 

Only the "N" is a variable in the above, the entry between colons is
the "type": "i" means it's an "integer" and the "A" just means it's a
printable character, in this case "T" for "true" or "F" for "false".

### junctions_all.bed, junctions_all.rum, junctions_high-quality.bed

These files give information on junctions. The bed files can be
directly uploaded to the UCSC browser. The 'high quality' bed file has
junctions that have known splice signals and are crossed by at least
one uniquely mapping read with at least 8 bases on each side of the
junction. The known junctions (those in your transcript database) are
colored blue, the others are colored green. Junctions with
non-canonical splice signals are colored slightly lighter. The score
is the number of uniquely mapping reads crossing the junction with at
least 8 bases on each side.  In the 'all' bed file, all junctions that
were found are given. The score is the number of reads (uniquely
mapping or not and any number of bases on either side) that crossed
the junction. In the 'all' file, high quality junctions are colored
blue and all others are colored red.  The '.rum' file has expanded
information on each junction, in spreadsheet (tab delimited) foramat.

* **intron**: exact coordinates of the gap
* **strand**: the strand of the intron. If the data are strand specific,
  then the strand of the intron is deduced from the direction of the
  read. If the data are not strand specific, then it is deduced from
  the splice signal. If, however, the splice signal is ambiguous
  (e.g. AT-AT), then this field is given a period "."
* **known**: This is one if the intron is in the transcript annotation file, zero otherwise
* **standard_splice_signal**: This is one if the splice signal is among the known splice signals: GTAG, GCAG, GCTG, GCAA, GCCG, GTTG, GTAA, ATAC, ATAG, ATAT.
* **signal_not_canonical**: this is zero if the splice signal is GTAG, it is one otherwise.
* **ambiguous**: This equals one if some number of initial bases of the intron could just as easily be the terminal bases of the exon. BLAT picks one, RUM will includes the other(s) and marks them all as ambiguous.
* **long_overlap_unique_reads**: number of reads that align across the intron and align uniquely and with at least 8 bases on each side.
* **short_overlap_unique_reads**: number of reads that align across the intron and align uniquely but do not have at least 8 bases on each side
* **long_overlap_nu_reads**: number of reads that align across the intron and do not align uniquely but have at least 8 bases on each side.
* **short_overlap_nu_reads**: number of reads that align across the intron and do not align uniquely and do not have at least 8 bases on each side. 

### inferred_internal_exons.bed
### novel_inferred_internal_exons_quantifications_NAME

These files give information on novel (unannotated) exons that are not
in your gene model file but were inferred to exist from the data.  The
bed file is formatted for the UCSC genome browser.

### mapping_stats.txt

A file that gives a breakdown of what percentage of the reads mapped,
and how many reads mapped to each chromosome

### Log files

RUM produces several different types of log files: debug-level and
error-level logs for the master job, debug-level and error-level logs
for each chunk (if you ran the job with `--chunks`), and the stdout
output for each chunk.

#### log/rum_errors.log

Records any errors the pipeline might have thrown, always check this
file for every run. This file is updated as the run proceeds so you
should keep an eye on it as the job is working. Ideally this should be
completely empty. If it is not empty, it may indicate a serious
problem or it may be a minor problem that did not affect the actual
results. If your job fails, this is the first place to look.

#### log/rum_errors_CHUNK.log

Errors from the individual chunks are logged here (if you ran the job
with `--chunks`). If the main rum_errors.log file indicates that one
or more chunks had errors, it would be a good idea to take a look at
one or more of these log files. Again, if everything goes perfectly,
these files should all be empty.

#### log/rum.log

Contains detailed messages about the progress of the job. It's
probably not worth looking at the file unless something went wrong and
you're trying to track down an issue.

#### log/rum_CHUNK.log

Contains details about an individual chunk.

Creating gene profiles
----------------------

Once you have multiple lanes mapped, there is a script called
'featurequant2geneprofiles.pl' in the scripts directory that will
create one spreadsheet of the normalized intensities with rows=genes
and columns=samples. Run it without parameters to get the usage: 

```sh
perl rum/bin/featurequant2geneprofiles.pl
```