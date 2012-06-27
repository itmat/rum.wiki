Installing Indexes
==================

After you've [installed RUM](Installing-RUM), you'll need to either
install or create indexes for any organisms that you want to map
against.

A RUM index provides several things:

* Bowtie index for the genome
* Bowtie index for the transcriptome
* The full genome as a FASTA file
* Gene annotations
* A configuration file that specifies some additional attributes

Each organism's index will be stored in a separate directory, and
you'll want a parent directory to contain all of your indexes. Note
that indexes can be rather large -- the latest index for the human
genome (hg19) requires about 6.3 GB of disk space.

We currently have the following indexes available:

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

If the index you need is not in this list you can either [create your
own index](Creating-indexes), or [write us](ggrant@pcbi.upenn.edu) and
we may be able to help.

You can install an index from the list above using the interactive
`rum_indexes` script, which comes with the RUM installation.  By
default it will install indexes in the location where you installed
RUM itself, but you can use the `--prefix` option to tell it to
install indexes somewhere else:

```sh
# Install them where you installed rum
rum_indexes

# Install them in ~/rum-indexes
rum_indexes --prefix ~/rum-indexes
```

The script will show you the list of indexes and prompt you for the
ones to install. You can do some other index maintenance tasks using
`rum_indexes`; please see `rum_indexes --help` for more information.

------------------------------------------------------------------------------

Next: [Creating indexes](Creating-indexes) or [running RUM](Running-RUM)