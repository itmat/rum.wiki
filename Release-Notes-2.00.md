User Interface
--------------

RUM 2.00 includes extensive changes to the user interface from the 1.x
versions.

* RUM_runner.pl has been renamed to rum_runner.

* Command-line options have changed. Long options start with two
  dashes, e.g. `--config` or `--strand-specific`. Short options only
  have one dash, e.g. `-o`. Please run `rum_runner help` for help
  information.

* rum_runner has multiple modes of operation, for running a pipeline,
  checking the status of a job, and performing other common
  actions. See actions, below.

### Actions

rum_runner now has several different actions you can run. An action is
specified by the first command-line argument:

* `rum_runner align ...`: Run the pipeline on a specified output
  directory, starting at the first step that hasn't already been run.


* `rum_runner clean -o *dir*`: Remove intermediate output files from a
  specified output directory. Useful if you ran `rum_runner align
  --no-clean ...`

* `rum_runner help [action]`: Get help. Use `rum_runner help *action*` to
  get help for a particular action.

* `rum_runner kill -o *dir*`: Stop a job running in a specified directory.

* `rum_runner status -o *dir*`: Check on the status of a job in a specified
  directory.

* `rum_runner version`: Print out the version of RUM.

Pick Up Where I Left Off
------------------------

Error Handling, Job Cancellation
--------------------------------

RUM 2.00 should handle errors and allow you to kill a running job a
little more smoothly than RUM 1.x. For example, if you are running RUM
in a terminal, simply hitting CTRL-C should kill the parent process as
well as all subprocesses. If you find that it doesn't, please open an
issue [here](https://github.com/PGFI/rum/issues).

Logging
-------

RUM will now use the popular `LOG::Log4perl` module for logging if you
have it installed, or will use a simpler home-grown logging module if
you don't. In either case, all of the log files will be placed in a
`log` subdirectory of the job directory.

* `rum.log` - Main log file, contains output from preprocessing,
  postprocessing, and monitoring chunks.

* `rum_errors.log` - Main error log file. This should be empty if all
  goes well.

* `rum_NNN.log`, where NNN is the number of a chunk. Contains output
  from processing a single chunk of reads. If you don't run with
  multiple chunks, this will be folded into `rum.log`.

* `rum_errors_NNN.log`. Errors for chunk NNN. This should be empty if
  all goes well.

Installation
------------

TODO: Describe me.
