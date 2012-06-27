Installing RUM
==============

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

Now that you've installed the RUM code, you will need to [install
indexes](Installing-indexes).

Restrictions
------------

RUM is freely available to academics and non-profit
organizations. However since RUM uses BLAT, users from industry must
first obtain a licence for BLAT from the Kent Informatics Website.

