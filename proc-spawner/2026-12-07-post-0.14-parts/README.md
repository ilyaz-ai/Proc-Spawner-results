# Proc-Spawner's corpus runs of 2026-12-07 (post-0.14, in parts on 8 machines)

`corpus-work.tar.xz` (10.8 MB; 360 MB unpacked, 1,571 entries) is the directory in which the runs of this collection
were joined and reported on, as it stood on 2026-12-07 at 07:30 UTC, without `corpora/` (the pinned sources, which
`make corpora` in Proc-Spawner fetches again).  Unpacked, it is `corpus-work/`.  `CONTENTS.txt` lists its parts with
sizes and the time of each part's newest file (UTC).  Beside it: `records.tar.xz`, the 15 records the reports wrote
from these runs (`records/`, the files of Proc-Spawner's `doc/large-subset/` and `doc/large-subset/tools/` of the same
names), and `jobs.tar.xz`, each job's log and result line and the joining machine's log (`jobs/`).

These are the first runs of Proc-Spawner's `main` after the merges of 2026-12-04 (decision D7, POSIX.1-2024 first;
the runner's known issues X79 and X86: a run cannot change its own record, and sees `/home`, `/root` and `/tmp`
empty), the runs that Proc-Spawner's `TODO.md`, part B, "The runner after X79 and X86", asked for.  Since 2026-12-07
Proc-Spawner's records of the corpus runs are made from them, and its documents count them (its commits `5807636` and
after); they replace [`../2026-12-01-post-0.14/`](../2026-12-01-post-0.14/) and
[`../2026-12-02-posix-first/`](../2026-12-02-posix-first/) there.

The records have the form, and the reports compare them by the rules, that the README of
[`../2026-11-17-post-0.12/`](../2026-11-17-post-0.12/README.md) describes, with the key `shellspawn` and the stand-ins
for every program a snippet calls, as in [`../2026-12-01-post-0.14/`](../2026-12-01-post-0.14/README.md).

## What made it

- **The code**: Proc-Spawner at commit `cc8c911` (branch `corpus-parts`, merged into `main` on 2026-12-07 as it
  stood at `d75bd14`), built on each machine.  The modules are those of `main` after 2026-12-04; what `corpus-parts`
  adds is in the tools: each tool that runs snippets runs in namespaces of its own
  (`large-subset-isolated.sh`), so that several run at once on one machine; the corpus is cut into jobs; each report
  saves what it reads from the runs (`-save`) and adds up several parts' saves (`-load`).  Proc-Spawner's `Changes`,
  post-0.14, has the details.
- **The parse results**: from `doc/large-subset/tools/parts/prep.tar.xz` of that commit, made on 2026-12-06 (the scan,
  11:17 to 11:25 UTC; the same digest as recorded in Proc-Spawner's `large-subset-state.md`): `samples.jsonl`,
  `samples.tsv`, `large-scan.jsonl`, `drops.tsv`, `parse.txt`, `provenance-prep.tsv` (the provenance file before any
  run marked it), and the 40 parts of the snippets.
- **The jobs**: 70, none waiting for another (`doc/large-subset/tools/parts/parts.mk`): `p01` to `p40`, every step of
  `make corpus-all` that runs snippets, for a fortieth of the snippets each (about 1,010), each snippet in the worker
  the whole corpus would give it; `env-RUN`, the 15 runs of `corpus-env-variants`; `end-MODE-rN`, the 15 runs of
  `corpus-endmodes`.
- **The machines**: 8 cloud sessions (4 processors each), each with 6 to 11 jobs weighted by their times in an
  earlier run, all of its jobs at once (`worker.sh`, `make -j8`; no more runs at once than processors).  Each job,
  when done, was pushed as a tarball to a branch of Proc-Spawner; a ninth machine fetched each as it arrived, joined
  it into this directory (`merge.pl -a`), and started each report as soon as its runs were in (`dispatch.sh`).
  - The start, at 07:00:08 UTC; the first job joined at 07:02:00; the last, the 70th, at 07:24:53.  Every job ended
    `ok`, with commit `cc8c911` (`jobs/*.result`); the jobs took 17 s to 1,397 s each.
  - The reports, then, from the parts' saves (`central.mk`, at Proc-Spawner's commit `ed1caff`, whose tools differ
    from `cc8c911` only in the match report's save of `-raw` and the list of parts): 14.9 s.  The same reports were
    made again from the joined runs (`LOAD=`, reading every run, 114 s): all 27 outputs, reports and records, byte for
    byte the same.  The archive holds the ones from the saves; `central*.log` are the logs of these steps
    (`central4.log` the last, from the saves).
- **Not redacted**: one line of `builtins.jsonl` (and of `builtins-run.jsonl`, the same before the reuse of answers),
  bash's output of `time find /`, lists the file system of the machine that ran it.  Since X86, `/home`, `/root` and
  `/tmp` are empty in a run, so it holds no other repository and nothing of the session: checked, as was the whole
  directory, for session identifiers.
- **Not in it**, against earlier collections: `blocks.jsonl`, `levels.*` (the step-3 classes came with the prepared
  inputs), `run.sh`, `all.log`, `heartbeat.txt` (no single `make corpus-all`; `jobs/` has the logs).

## What was run

- **The snippets**: the 40,465 that the large parser of `main` accepts (the same as on `posix-first`): `TL:` tldr
  29,234, `NB:` NL2Bash 10,081, `SC:` ShellCheck's tests 1,032, `PB:` 49, `PS:` 43, `BC:` 26.
- **The steps of `make corpus-all`**, each as in the collection of 2026-11-17: the base run (`run/`) and its logging
  run (`q/`); the builtins alone (`builtins.jsonl`); the environment varied (`env/`); step 2 (`step2/`); step 3,
  control (`step3/`) and affects-shell (`step3-affects-shell/`); the races (`races/`: none called chance by the code
  `race`, so it ran nothing); the end modes of K5 (`endmodes/`); the match's logging runs (`match/`).  Split by
  snippet, a step that selects from the results of an earlier one (step 3's logging runs, the races) selects within
  each part from that part's results.

## The counts, in short

The match over every environment, as the run made it (`match.txt`): 38,545 snippets alike in every environment; 5 where dash and bash
agree and ShellSpawn does not; 1,902 where dash and bash differ in some or all environments; 13 timeouts; 38,545 + 5 +
1,902 + 13 = 40,465.  Of the 1,907 where ShellSpawn is not as both shells: legalized by rulings 1,851, awaiting A12 0,
chance 48, not legalized 8 (1 of them an open item of Proc-Spawner's TODO).  The base run alone (`runreport.txt`):
ShellSpawn differs where dash and bash agree in 14 snippets, chance 0, messages worded as neither 60.

Against [`../2026-12-02-posix-first/`](../2026-12-02-posix-first/) (as remade there after R3: 38,545 alike, 1,852 legalized,
48 chance, 7 not legalized, 13 timeouts): every snippet that moved did so by timing, by chance, or by Proc-Spawner's
known issue X106, fixed 2026-12-03, which these runs are the first to show; snippet by snippet in Proc-Spawner's
`doc/large-subset/large-subset-environment.md`, section 11.

## Using it

From Proc-Spawner's directory, on `main` at `d75bd14` or later: `tar -xJf .../corpus-work.tar.xz` gives
`corpus-work/`; `make corpora` fetches the pinned sources if a step needs them; `make corpus-rereport` (as root,
after `perl Makefile.PL && make`) makes the reports again from the stored runs without running a shell.  The runs
themselves need root, the users `rc0` to `rc3`, and `/runcompare` (Proc-Spawner's `doc/test-pools.md`, section 0); to
run them in parts on several machines: `doc/large-subset/tools/parts/` there.

## Remade afterwards

Reading these runs against those of 2026-12-02 found two things, both fixed in Proc-Spawner (commit `10d2242`):

- **Its known issue X117**, a fault of the base run's report (`large-subset-runreport.pl`): an argument holding a
  newline makes an empty line in the calls' log, and the report dropped it when that call was logged last in one
  shell only, so `NB:738` (here and on 2026-12-02) and `NB:976` (here) counted as ShellSpawn as neither where it is as
  bash.
- **A race**, `NB:12523` (`find $DiskName … | sort … >> $TMPFILE`) in step 3's setup `control/s3`: `find`'s pattern
  sees the file that `sort`'s redirection makes, or not (by hand, 100 runs each: dash 19 times, bash 13, ShellSpawn
  never); a line of Proc-Spawner's list of known differences names it chance now.

`make corpus-rereport` then made every report and record again from these runs with the fixed tools, without running
a shell: the record of the base run's differences, of the variants and of the match changed by those two; every
other record came out as in `records.tar.xz`, byte for byte, and so did the reports in `corpus-work/` but
`builtins-differences` (the examples named in another order: Proc-Spawner's `large-subset-rereport.sh` now gives
the builtins report `-order`, as the run did).  Proc-Spawner's records are the remade ones; `records.tar.xz` holds
the records as the run wrote them.

The count after that (Proc-Spawner's documents give it): the match 1,907 = 1,851 legalized + 49 chance + 7 not
legalized; the base run: ShellSpawn as dash 967, as bash 132, as neither 153, known chance 0, 14 timeouts.

## Checked

- The archive's SHA-256 sums: `SHA256SUMS`.
- 2026-12-07: the archive unpacked into a fresh clone of Proc-Spawner's `main` (`d347924`), the records of
  `records.tar.xz` put in place, `make corpus-rereport` (9 minutes): every record and every report came out as the
  run made them but `large-subset-builtins-differences.tsv` (the same rows, other examples named, as above).
- `match/q.ids` is the list of one part, not of the whole run (the parts were joined so); the match's logging runs
  in `match/qbase` hold all 1,920 snippets it names.
- Before packing: the reports from the parts' saves against the reports from the joined runs, 27 outputs, byte for
  byte (above).
