---------------------------------------------------

Note: If you are a RUM 1.x user and you haven't read the [release
notes for RUM
2.0.1](https://github.com/PGFI/rum/wiki/Release-Notes-2.0.1), please
do so. That version contains lots of changes from RUM 1.x.

---------------------------------------------------

rum_runner usability changes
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

* Quantifing novel exons

* Make `rum_runner status` indicate whether rum is currently running
* Fix an issue where known and novel junctions were being colored the same (#93)

* Make --chunks a required option
* Documentation and error message improvements
* Speed up quantifyexons.pl's worst-case performance

The full list of issues addressed in this release is [here]().