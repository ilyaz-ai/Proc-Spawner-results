# Proc-Spawner's corpus runs of 2026-12-01 (code label post-0.14)

`corpus-work.tar.xz` (9.9 MB; 336 MB unpacked, 1,982 files) is the directory `corpus-work/` of the session that
made the runs, as it stood on 2026-12-01 at 16:24 UTC, without `corpora/` (the pinned sources, which `make corpora`
in Proc-Spawner fetches again).  `CONTENTS.txt` lists its parts with sizes and the time of each part's newest file
(UTC).

These are the records behind the corpus counts of Proc-Spawner's documents since 2026-12-01: its `README.md`, "How
close to dash and bash"; `doc/large-subset/large-subset-state.md`, sections 3 and 7;
`doc/large-subset/large-subset-environment.md`, sections 1 to 3 and 9 to 12; `doc/large-subset/large-subset-match-raw.md`.
They replace, for those documents, the collection [`../2026-11-22-post-0.13/`](../2026-11-22-post-0.13/).  The
snippets the parser rejects are not run here: their collections are the two `2026-11-26-…` ones.

The records have the form, and the reports compare them by the rules, that the README of
[`../2026-11-17-post-0.12/`](../2026-11-17-post-0.12/README.md) describes ("The records", "How the reports compare the
shells"); what it says of the three shells, the isolation of each run, the recorders and the environments holds here
too.  Two things differ from the collections before this one:

- **The names.**  These records have the key `shellspawn` where the earlier ones have `ours`, and these reports the
  class `SHELLSPAWN` where the earlier ones have `OURS` (Proc-Spawner's decision D5).
- **Stand-ins for every program a snippet calls** (Proc-Spawner's decision D6, its known issue X84).  The runs of
  2026-11-22 gave a snippet only the recorders of the programs on the runner's list
  (`large-subset-programs.txt`); a program not on it was not found (status 127 in every shell), so the shells'
  arguments to it were never compared.  Here each program a snippet calls that is not on the list and is no builtin of
  dash, bash or ShellSpawn gets a stand-in for that snippet's runs alone, which logs its arguments and answers as the
  recorders do.  A record names those programs under the key `standin_added`.

What a reader of this repository alone is missing, and where it is: the repository's [`README.md`](../../README.md).

## What made it

- **The runs**: `make corpus-all` on Proc-Spawner's branch `main`, at commit `299deb6` (post-0.14 with its known
  issues X87 and X88 fixed and X89 in part), from an empty `corpus-work/`, as root, 4 workers, the spawn primitive as
  built (posix_spawn).  The parse results came from the stored scan (`OLDSCAN=`, `SCCACHE=`: reparsed, not
  rescanned).  The first start, at 09:59:37 UTC, stopped after 36 seconds at the step that needs ShellCheck, which was
  not installed in the container; after `pip install shellcheck-py==0.11.0.1` the second start, at 10:00:42 UTC, went
  on from there (make kept the corpora and the samples the first start had made) and ended at 16:21:42 UTC with
  status 0.  `all.log` is the output of both starts (its last line `ALL DONE rc=0`), `heartbeat.txt` the machine's
  uptime every 30 seconds meanwhile (no gap longer than 31 seconds, no restart), `run.sh` the script that started
  them.  No step of the runs was run twice.
- **The reports and records**: as the run's own tools made them; none was made again.

The records derived from these runs are in Proc-Spawner, `doc/large-subset/tools/` (on `main` since the commit that
stamps them): `large-subset-run-differences.tsv`, `-builtins-differences.tsv`, `-env-variants.tsv`, `-env-setups.tsv`,
`-step3.tsv` (step 3's classes), `-env-control.tsv`, `-env-affects-shell.tsv`, `-endmodes.tsv`, `-env-races.tsv`,
`-match.tsv`, the three-way
comparison's `large-subset-threeway-db.jsonl` and `-threeway-differences.tsv`, the calls of the match
`large-subset-match-calls.jsonl`, `-env-control-calls.jsonl` and `-env-affects-shell-calls.jsonl`, and
`doc/large-subset/large-subset-provenance.tsv`.  Of these, `-step3.tsv` and `-endmodes.tsv` came out the same as
from the runs of 2026-11-22; the others changed.

Which runs and which code made each of Proc-Spawner's records of the corpus runs is its file
`doc/large-subset/tools/large-subset-tables-used.tsv` (shipped in its distribution, checked by its `t/records.t` in
every `make test`): for the 18 records that come from a `make corpus-all`, it names this collection, the SHA-256 of
`corpus-work.tar.xz` (as in `SHA256SUMS`), and each record's SHA-256; the other 3 come from the two `2026-11-26-…`
collections.

## What was run

- **The snippets**: the 40,409 that Proc-Spawner's large parser on `main` accepts, the same as on 2026-11-22: the rows
  of `samples.tsv` whose column `large` is 1.  `TL:` tldr 29,231, `NB:` NL2Bash 10,039, `SC:` ShellCheck's tests
  1,021, `PB:` 49, `PS:` 43, `BC:` 26.
- **The steps of `make corpus-all`**, each as in the collection of 2026-11-17: the base run (`run/`) and its logging
  run (`q/`); the builtins alone (`builtins.jsonl`); the environment varied (`env/`); step 2 (`step2/`); step 3,
  control (`step3/`) and affects-shell (`step3-affects-shell/`); the races (`races/`: one snippet, run 20 times in
  each of its 4 environments); the end modes of K5 (`endmodes/`); the match's logging runs (`match/`).

## The counts, in short

The match over every environment (`match.txt`): 38,523 snippets alike in every environment; 1,873 where ShellSpawn
is not as both shells (legalized by rulings 1,716, awaiting decision A12 67, chance 47, not legalized 43); 13
timeouts; 38,523 + 1,873 + 13 = 40,409.  Counted again from these runs with Proc-Spawner's list of known differences
as it stood after them (`large-subset-match-known.tsv`: three lines added from reading these runs, and the row of A12
narrowed to a bare `~`): legalized 1,717, awaiting A12 66, chance 47, not legalized 43, 2 of them open items of
Proc-Spawner's TODO; Proc-Spawner's records and documents give these.  The base run alone (`runreport.txt`): ShellSpawn differs where dash and bash
agree in 2 snippets (`printf -v`), chance 2, messages worded as neither 55.

Against the runs of 2026-11-22 (counted with the same tools: 38,594 alike, 1,802 not as both shells, 13 timeouts):
72 snippets left the alike ones and 1 joined them.  Of the 72, 70 now show, through the stand-ins (above), how the
shells pass arguments to programs that were not found before; in `TL:linux/ttyplot.md:12` the stand-in that now
reads its input shows a race (chance); `NB:1168` names a file by the clock's seconds (chance).  What each count means, and the snippets behind the changes: Proc-Spawner's documents above and its
`Changes`, under post-0.14.

## What varies from run to run

In the match, 2 snippets came out unstable (their two runs of dash and bash in one environment differ): `NB:5776`,
`{ echo foo; cat bar; } | tee bar > /dev/null`, and `SC:Analytics.hs:prop_checkRedirectToSame2`, `cat lol | sed -e
's/a/b/g' > lol`; in both a command truncates a file that another is still reading.  The races step ran one snippet 20
times in each of its 4 environments, `TL:common/progress.md:20`, `command & progress -m -p $!`: dash and bash gave the
same result in all 20 runs, and ShellSpawn its own (`$!` empty: ShellSpawn runs `command` in the background without a
process; Proc-Spawner's known issue X98).

## Checked

- 2026-12-01, after packing: the archive unpacked into a clean checkout of commit `299deb6` (with the five records the
  runs write themselves, as they wrote them), and Proc-Spawner's `make corpus-rereport`, which remakes every report
  and record from the stored runs without running a shell, gave all of its records byte for byte as the run had
  written them.
- `SHA256SUMS` holds the archive's SHA-256.

## Using it

From Proc-Spawner's directory, at commit `299deb6` or later: `tar -xJf .../corpus-work.tar.xz` gives `corpus-work/`;
`make corpora` fetches the pinned sources into `corpus-work/corpora/` if a step needs them.  The reports can then be
made again without running anything (`make corpus-rereport`, as root, after `perl Makefile.PL && make`, which
`large-subset-builtins.pl` needs).  The runs themselves need root, the users `rc0` to `rc3`, and `/runcompare`
(Proc-Spawner's `doc/test-pools.md`, section 0).
