Running a job on a cluster
==========================

Certain parts of the RUM pipeline can be parallelized on a cluster in
order to reduce the total running time. A RUM job is divided into
three separate phases. In the first phase, *preprocessing*, we perform
some checks on the input files of reads, and split them up into
subsets, or "chunks", if we are running the job on a cluster. In the
second phase, *processing*, we align the reads to the genome and
transcriptome. Each chunk can be processed independently on a separate
machine. In the last phase, *postprocessing*, we merge the results
from all the chunks together and create some reports.

The general strategy for parallelizing a RUM job will follow these
steps. First we run the preprocessing phase on one node to split the
input into *n* chunks. Then we run *n* tasks in parallel to process
the chunks. We need to wait for the chunks to finish the processing
phase, and then we run one postprocessing task on one node to gather
all the results.

RUM supports the Sun Grid Engine architecture directly, but you can
probably run a RUM job in parallel on any cluster where you have
access to a shell on all of the machines. This document illustrates
how to run a job in parallel on an SGE cluster and how to manually
parallelize a job in general.

Sun Grid Engine
---------------

If you happen to be using Sun Grid Engine, you can split up a job and
run it on a cluster all in one command, using the `--chunks` and
`--qsub` options. For example, if you wanted to run a job in 30 chunks
on `forward.fq` and `reverse.fq` in the current directory, assuming
you have the rum indexes installed in ~/rum-indexes, you could run:

```sh
rum_runner align         \
    --output sample123   \
    --name   sample123   \
    --index  indexes/mm9 \
    --chunks 30          \
    --qsub               \
    forward.fq reverse.fq
```

The `--output`, `--name`, and `--index` options are standard for all
jobs, and the *.fq files are just the input reads. `--chunks 30` tells
RUM to split the job into 30 chunks, and `--qsub` tells it to submit
each of those chunks as a job on the grid engine.

Other clusters with shell access
--------------------------------

If your cluster is not based on Sun Grid Engine, but is Linux-based,
you can probably still use RUM to process the input in parallel on
your cluster, but you will need to run the job in several steps.

### Initialization

The first step is to "initialize" the job. This command should run
very quickly, and simply creates the output directory and sets up the
job configuration file:

```sh
rum_runner init          \
    --output sample123   \
    --name   sample123   \
    --index  indexes/mm9 \
    --chunks 30          \
    forward.fq reverse.fq
```

### Preprocessing

After the job is initialized, you can run the "preprocessing" phase, which splits the input file up into chunks:

```sh
rum_runner resume      \
    --output sample123 \
    --preprocess
```

The `--preprocess` option tells it just to do the preprocessing phase
and then stop.

### Processing

The next step is to actually process each chunk. You would do that by
running a command like this for each chunk:

```sh
rum_runner resume      \
    --output sample123 \
    --child            \
    --chunk $chunk
```

where `$chunk` is an integer between 1 and the number of chunks you
specified with the `--chunks` option in the "rum_runner init" command.

The --child option is required, in order to tell RUM that this is a "child" process, and not the parent process which spawns the child processes.

If you were running a job in 30 chunks, you would submit a command
like the above for `$chunk` from 1 through 30. The method you actually
use to submit the jobs will depend on the architecture of your
cluster. At the very least, you should be able to write a simple shell
script that ssh'es into N nodes and runs a command similar to the
above on each node.

If you leave the `--chunk` option out, RUM will launch all N chunks at
the same time, on the current machine. You probably don't want to do
this unless you have plenty of RAM on that machine; at least 6 GB per
chunk for a mammalian genome.

### Postprocessing

After all the chunks have finished, you will need to run a
postprocessing step on one node to merge all the results together:

```sh
rum_runner resume      \
    --output sample123 \
    --postprocess
```

Customizing RUM for another cluster
-----------------------------------

If you do not want to script jobs for your cluster as described above,
you can most likely get the behavior you want by adding another class
to the RUM source code.

RUM::Platform::Cluster is an abstract base class for interfacing with
a cluster. There is currently only one implementation:
RUM::Platform::SGE.  If you want to customize RUM so that rum_runner
will automatically distribute work on your cluster, you should be able
to write another class that extends RUM::Platform::Cluster, and put
the platform-specific code in there. Please see RUM::Platform::SGE as
a model implementation.

Troubleshooting
---------------

If while running the chunk jobs, you get errors like:

    It seems like rum_runner may already be running in ...

it may mean that you have forgotten to add the `--child` option to the
`rum_runner resume --chunk ...` commands. The `--child` option is
important because it tells the RUM process that it is not the
top-level RUM process, and that it should automatically acquire a lock
that will allow it to run in the specified directory.