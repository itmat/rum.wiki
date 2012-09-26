---------------------------------------------------

Note: If you are a RUM 1.x user and you haven't read the [release
notes for RUM
2.0.1](https://github.com/PGFI/rum/wiki/Release-Notes-2.0.1), please
do so. That version contains lots of changes from RUM 1.x.

---------------------------------------------------

The major changes between RUM 2.0.2 and 2.0.3 are to address some
bugs, improve usability, and improve performance for some jobs. Please
see more details below.

Bug fixes
---------

The most notable bug that was addressed is #93. In the junction *.bed
files, we were coloring known and novel junctions with the same
colors, where they should have been two different colors. This has
been fixed in 2.0.3.

Usability changes
----------------------------

We have added some actions to rum_runner in order to improve the
usability.

* `rum_runner stop` now stops a running job but leaves it intact
* `rum_runner kill` stops a running job and removes all of its output files
* `rum_runner init` initializes a new job but does not run it
* `rum_runner align` now starts a new job from scratch but does not restart an existing job
* `rum_runner resume` will resume a previously run or initialized job from wherever it left off

Logging changes
---------------

We have attempted to tune the logging output so that the error log
files only contain information about actual error conditions, and not
false alarms.

We now start a new set of log files every time `rum_runner` is run. We
archive any old log files and leave them around as a tar.gz file.

Performance improvements
------------------------

* Quantifying novel exons

* Make `rum_runner status` indicate whether rum is currently running


* Make --chunks a required option
* Documentation and error message improvements
* Speed up quantifyexons.pl's worst-case performance

The full list of issues addressed in this release is [here]().

Alignment changes
-----------------

Several of the changes have affected the alignment algorithm
slightly. By default, we now cap the number of alignments produced by
bowtie at 100. The purpose of this change is to avoid situations where
we have to consider thousands of combinations of Bowtie mappings,
resulting in poor performance. The effect of this change is that RUM
may now suppress some ambiguous Bowtie alignments that used to be
included in the results.

We also fixed a bug in the code that processes the Bowtie genome
alignments. Prior to 2.0.3, we were accidentally suppressing many
non-unique alignments for paired reads.

The net effect of both of these changes is that RUM 2.0.3 may produce
more alignments for some reads and fewer alignments for other
reads. We analyzed the changes in the number of alignments for reads
for a typical job, consisting of approximately 87 million reads of
length 101 mapped against the hg19 index. We place each read in a
class according to the number of alignments that RUM produced for it:
"none", "unique", and "non-unique". For this data set, 99.985% of the
reads were put in the same class by both versions of RUM.

The following table shows the number of reads that moved from one
class to another, for each combination of classes:

<table>
  <tr>
    <th>Old mapping</th>
    <th>New mapping</th>
    <th>Number of reads</th>
    <th>Percent of all reads for job</th>
  </tr>

  <tr>
    <td>unique</td><td>unique</td><td>68655126</td><td>78.08057%</td>
  </tr>

  <tr>
    <td>none</td><td>none</td><td>10011229</td><td>11.38564%</td>
  </tr>

  <tr>
    <td>non-unique</td><td>non-unique</td><td>9249449</td><td>10.51928%</td>
  </tr>

  <tr>
    <td>unique</td><td>non-unique</td><td>9641</td><td>0.01096%</td>
  </tr>

  <tr>
    <td>non-unique</td><td>unique</td><td>2514</td><td>0.00286%</td>
  </tr>

  <tr>
    <td>unique</td><td>none</td><td>410</td><td>0.00047%</td>
  </tr>

  <tr>
    <td>non-unique</td><td>none</td><td>173</td><td>0.00020%</td>
  </tr>

  <tr>
    <td>none</td><td>non-unique</td><td>18</td><td>0.00002%</td>
  </tr>

  <tr>
    <td>none</td><td>unique</td><td>3</td><td>0.00000%</td>
  </tr>

</table>


