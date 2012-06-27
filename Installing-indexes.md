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

Running RUM
-----------

After you've installed RUM and one or more indexes, please run
`rum_runner help` to see usage information. Please also see the [main
user guide](http://www.cbil.upenn.edu/RUM/userguide.php) for an
explanation of the pipeline and the output files.

