Running a job on a cluster
==========================

Sun Grid Engine
---------------

If you happen to be using Sun Grid Engine, you can split up a job and
run it on a cluster all in one command, using the `--chunks` and
`--qsub` options. For example, if you wanted to run a job in 30 chunks
on `forward.fq` and `reverse.fq` in the current directory, assuming
you have the rum indexes installed in ~/rum-indexes, you could run:

```sh
rum_runner align \
    --output sample123   \
    --name   sample123   \
    --index  indexes/mm9 \
    --chunks 30          \
    --qsub               \
    forward.fq reverse.fq
```