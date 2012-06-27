About RUM
=========

 <img style="float:right" src="http://www.cbil.upenn.edu/RUM/RUMPC2_small2.gif" class="float: right"></img>

**RUM is an alignment, junction calling, and feature quantification
  pipeline specifically designed for Illumina RNA-Seq data.**

*RUM can also be used effectively for DNA sequencing (e.g. ChIP-Seq)
and microarray probe mapping.*

*RUM also has a strand specific mode.*

*RUM is highly configurable, however it does not require fussing over
options -- the defaults generally give good results.*

Publication
-----------

[Comparative Analysis of RNA-Seq Alignment Algorithms and the RNA-Seq Unified Mapper (RUM)](http://www.ncbi.nlm.nih.gov/pubmed/21775302?dopt=Abstract) Gregory R. Grant, Michael H. Farkas, Angel Pizarro, Nicholas Lahens, Jonathan Schug, Brian Brunk, Christian J. Stoeckert Jr, John B. Hogenesch and Eric A. Pierce.

Restrictions
------------

RUM is freely available to academics and non-profit
organizations. However, since RUM uses BLAT, users from industry must
first obtain a license for BLAT from the Kent Informatics Website.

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
described in more detail in a [later section](Running-RUM) of this user
guide.

![RUM workflow](http://www.cbil.upenn.edu/RUM/workflow_new1_noicon_small.jpg)

Contact
-------

Please email *Gregory Grant* with any questions or comments: [ggrant@pcbi.upenn.edu](ggrant@pcbi.upenn.edu).

Credits
-------

<img style="float:left" src="http://www.cbil.upenn.edu/RUM/penn_logo.jpg"></img> &nbsp; <img style="float:left" src="http://www.cbil.upenn.edu/RUM/kirby_icon.jpg"></img> &nbsp; <img style="float:left" src="http://www.cbil.upenn.edu/RUM/pcbiLogo.gif"></img> &nbsp; <img style="float:left" src="http://www.cbil.upenn.edu/RUM/bckgrd_itmat_logo.png"></img> &nbsp; <img style="float:left" src="http://www.cbil.upenn.edu/RUM/eupathdb_icon.jpg"></img>


Gregory R. Grant<sup>1,2,4</sup>, Michael Farkas<sup>3</sup>, Angel Pizarro<sup>2</sup>, Nicholas Lahens<sup>5</sup>, Jonathan Schug, Brian Brunk<sup>1</sup>, Christian J. Stoeckert Jr<sup>1,4</sup>, John B. Hogenesch<sup>1,2,5</sup> and Eric A. Pierce<sup>3</sup>

1. [Penn Center for Bioinformatics](http://pcbi.upenn.edu/), University of Pennsylvania School of Medicine, Philadelphia, PA 19104
2. [Institute for Translational Medicine and Therapeutics](http://itmat.upenn.edu/), University of Pennsylvania School of Medicine, Philadelphia, PA 19104
3. [F.M. Kirby Center for Molecular Ophthalmology](http://www.med.upenn.edu/kirbycenter/index.shtml), University of Pennsylvania School of Medicine, Philadelphia, PA 19104
4. [Department of Genetics](http://www.med.upenn.edu/genetics/), University of Pennsylvania School of Medicine, Philadelphia, PA 19104
5. [Department of Pharmacology](http://www.med.upenn.edu/pharm/), University of Pennsylvania School of Medicine, Philadelphia, PA 19104 

------------------------------------------------------------------------------

Next: [Installing RUM](Installing-RUM)