Here are some ideas for future enhancements of RUM.

Goals
=====

* More consistent logging
* Better ability to recover from failures
* Ability to install from CPAN
* More conventional command-line options
* Enable more efficient job scheduling

Logging
-------

It would be great if we could make the components of RUM a little more consistent about logging. I think it can be difficult for users to know where to look to determine the status of their jobs. We may want to consider using a logging library log Log::Log4perl in order to encourage consistent logging practices, but at the very least, we can implement a simple common logging module and gradually change all of the scripts to use it. We can even start with a simple implementation of a logging module that delegates to Log4perl if Log4perl is installed, otherwise prints the log messages without delegating. 

Here are some goals I have for RUM logging:

### Log Levels

The logging module should provide multiple logging levels for different levels of severity. There is a pretty clear precedent for this in the major logging utilities used by several programming languages. For example, logging libraries for Ruby, Python, Java, and Perl all differentiate between *FATAL*, *ERROR*, *WARN*, *INFO*, and *DEBUG* level messages:

* **FATAL** - Conditions that cause a script to fail, for example the inability to read from an input file or write to an output file.

* **ERROR** - Conditions that should not occur and may indicate a
    serious problem, but are not presently stopping RUM. For example:

    * A failure in a sub-process that we will attempt to restart.
  
    * Badly formatted data on a line of input.
  
* **WARN** - Conditions that may result in some output data being
    erroneous. For example:
    
    * Inconsistant data, e.g. a start position that's greater than an
      end position.

    * Fields in input that are empty when they should be populated.
    
* **INFO** - High-level messages about the progress of a script.

    * A major subprocess is starting.

    * A major subprocess is ending.
    
    * Report information about the size of input, e.g. "100,000,000
      lines read from foo.fa".
    
* **DEBUG** - Low-level messages useful for debugging, but which a
    user would not generally want to see.

A RUM script should call a logging function and give it a message and a level. The logging module can then route the message appropriately.

### Controlling Output Levels

RUM should allow a user to control how much logging output is produced, both to stdout and to the log files. We could allow this by having a consistent set of command line options, or by having a configuration file. For example, we could say that by default all programs print  *FATAL*, *ERROR*, and *WARN* messages to their log file. A `-v` option would cause them to print *INFO*-level messages as well, and a `-d` option would cause them to produce *DEBUG* output.

### Controlling Output Location

It might be useful to allow the user to control where logging output is printed. For example, some users might want a separate log file for each run of each script. In this case the name of the file could capture information about the script name and perhaps the job id or chunk number. Others might want all logging to be appended to a single file. In this case we would want each line in the logging output to indicate which script and job id or chunk number it came from.

We could easily control this using Log4perl; its configuration file handles these kinds of concerns. If we don't use Log4perl, we may want to control the the logging output with command-line options.

### Integration with Log::Log4perl

We can initially write a logging library that mimics Log::Log4perl but supports only a very small subset of its features. For example, the library could be used as follows:

```perl
use RUM::Logger;
use Getopt::Long;

my $log = RUM::Logger->get_logger(__PACKAGE__);

GetOptions("verbose|v" => \(my $verbose),
             "debug|d" => \(my $debug));

$log->level($INFO) if $verbose;
$log->level($DEBUG) if $debug;
 ...

$log->info("Read $count lines from $in_filename") if $log->is_info;
 $log->debug("Got line $line") if $log->is_debug;
```

The `get_logger` method could check to see of Log::Log4perl is installed. If so, it would simply delegate to Log::Log4perl and return one of its loggers. This way, if a user has Log::Log4perl installed, they can control the behaviour of the logging through a LOG::Log4perl configuration file. If they don't have it installed, `get_logger` would return a `RUM::Logger` object that provides the following functions:

* `$log->level(LEVEL)` - Set the log level
* `$log->is_debug()` - Return true if debug-level logging is on
* ... repeated for all the other levels
* `$log->debug(MESSAGE)` - Log the message if debug-level logging is on
* ... repeated for all the other levels

Installation
------------

Since RUM is a Perl project, it would be desirable if users could install it using standard CPAN tools. We have already migrated it into a CPAN-like directory structure and added a Build.PL file which performs most of the tasks involved in installing a module. At some point we should consider publishing RUM to CPAN. Then users could insall RUM simply by running `cpan -i RUM::Pipeline` or something like that.

Before we do that, we should probably adopt a standard naming convention for all of the scripts. If a user installs a module, all the scripts in the bin directory would get installed into a bin directory on their path. We don't want to clutter up the users environment, so we should make all of the scripts start with "rum_" or "rum-" or something.

Command-Line Options
--------------------

There is a significant amount of code in RUM that deals with parsing command-line options. Getopt::Long is a standard library that handles this. It has been around for a long time and is well-vetted. We can migrate all of the scripts to use Getopt::Long to parse command-line options, and probably not change the behavior of the scripts. This would be a fairly straightforward and easy task.

The only issue here is that most of the RUM scripts accept long options prefixed with a single dash, using underscores as word separators, for example `-preserve_names` rather than `--preserve-names`. While this is certainly valid, I would say that it's not the convention that most Linux command-line tools follow. I would recommend that we try to adhere to [GNU conventions](http://www.faqs.org/docs/artu/ch10s05.html) for command-line options when possible. In general I think this means we should use options prefixed by two dashes with words separated by a single dash, and use short single-character options for very common options. For

I would propose that we move towards this style but remain backwards-compatible for now. For example, we could set up the options for `merge_sorted_RUM_files.pl` as follows:

```perl
GetOptions("chunk_ids_file|chunk-ids-file|n=s" => \(my $chunk_ids_file));
```

Then users would be able to call `merge_sorted_RUM_files.pl` using the current option style:

    merge_sorted_RUM_files.pl -chunk_ids_file chunks <FILES>

as well as the GNU style:

    sort_RUM_by_location.pl --chunk-ids-file chunks <FILES>


### Prefer Named Parameters over Positional Arguments

Currently some of the RUM scripts require several positional arguments on the command line, some of which are input files, some output files, and some options to control the execution of the program. I think that for any given script, if it uses positional arguments, those arguments should all be of the same type, e.g. they should all be input files, or all be tasks to run. We should not support a mixture of input files and output files as positional arguments, because that makes it very easy for a user to specify the files in the wrong order and unintentonally destroy their input files.

For example, `sort_RUM_by_location.pl` is called with the input file first, followed by the output file:

    sort_RUM_by_location.pl RUM_Unique.1 RUM_Unique.1.sorted
    
`merge_sorted_RUM_files.pl` is called with the output file first, followed by the input files:

    merge_sorted_RUM_files.pl RUM_Unique.sorted RUM_Unique.[12].sorted
    
It can be difficult for a user to remember that the order of the files is different for the two scripts. I would recommend that for scripts like these, we instead use named arguments to specify the output files and list the input files as positional arguments. So the two scripts would now be called like:

    sort_RUM_by_location.pl --output RUM_Unique.1.sorted RUM_Unique.1
    merge_sorted_RUM_files.pl --output RUM_Unique.sorted RUM_Unique.[12].sorted
    
Or with the short `-o` option:

    sort_RUM_by_location.pl -o RUM_Unique.2 RUM_Unique.2.sorted
    merge_sorted_RUM_files.pl -o RUM_Unique.sorted RUM_Unique.[12].sorted

### RUM_runner.pl options

Both of the suggestions I made above apply in particular to `RUM_runner.pl` script. Perhaps the most basic way to call `RUM_runner.pl` is:

    RUM_runner.pl \
      <configfile> \
      <forward-reads>,,,<reverse-reads> \
      <output dir> \
      <num chunks> \
      <name>

In running `RUM_runner.pl`, I have found a few things that I think we can improve on:

1. As mentioned above, having too many positional arguments can be
   confusing, because it can be hard to remember the order of them.

2. Having the forward and reverse reads specified as a `,,,`-delimited
   pair makes it so that the shell doesn't resolve the path.  For
   example, if I do:
   
        RUM_runner.pl ... ~/forward.fq,,,~/reverse.fq ...
        
   the shell doesn't expand `~/` to my home directory, so the Perl
   script actually gets the literal value
   "~/forward.fq,,,~/reverse.fq" passed into it. This can be
   surprising to a user, since we're normally used to the shell
   expanding filenames
   
I would recommend that we instead use named arguments:

    RUM_runner.pl \
      --config     <config-file> \
      --forward    <forward-reads> \
      --reverse    <reverse-reads> \
      --output-dir <output-dir> \
      --chunks     <num-chunks> \
      --name       <name>
      
While this is certainly a bit more verbose, I think it's more self-documenting, and it also allows us to make the error messages a little more explanatory. For example, if a user left out the `--config` option, we could simply say:

    Please provide a config file with the --config argument.

Parsing these named arguments will require very little code using Getopt::Long.

Job Scheduling
--------------

There are several places where we kick off a task using `system`, and does not check the exit status. This is always a little risky; we should probably always check the exit status of any call we make to `system` or any commands we run in backticks.

There are also a few places where we kick off jobs in the background using a call to `system`. We should always keep track of the child process IDs that we spawn, so we can `wait` for them and avoid creating zombie processes. This would allow us to make sure that a KILL signal sent to one process causes all of its subprocesses to terminate also.

Currently the main "pipeline" of RUM is encapsulated in a shell scripts: pipeline_template.sh. RUM\_runner.pl reads that file in, makes some pattern substitutions in it, and executes it. This shell script contains many commands, and it's a little difficult for the master process to keep track of the status of the child processes. If we had RUM\_runner.pl or some module execute all the steps in the pipeline explicitly, we could keep track of all the child process ids and generally keep better track of the status of the child processes.

Grid Engine Features
--------------------

I'm not very familiar with GridEngine, but it provides some features that we don't seem to be using that might help us organize the list of tasks that RUM runs. Here is a list of some features I've seen.

We may want to consider using qsub's `-hold_jid` option to schedule jobs that can't be run until another job has finished. If we did this, then rather than submitting a single monolithic shell script to the grid engine, we could submit a chain of individual jobs, each one depending on the one before it. I'm not sure if this has any real advantages

We should consider using qsub's `-t` option, which schedules an "array" of similar tasks. 

It might be good to make sure that each script has access to some information about its task name and possible job id. This would allow the logging module to include those values in all log messages that the script produces.

GridEngine sets some environment variables in the environment of the tasks that it runs. For example, JOB\_ID contains the numeric job id, and SGE\_TASK\_ID contains the task id for a job that's part of an array. We can use these variables from within the RUM Perl scripts in order to identify the job in log messages. We may want to make our new common logging module automatically include these values in log messages.


