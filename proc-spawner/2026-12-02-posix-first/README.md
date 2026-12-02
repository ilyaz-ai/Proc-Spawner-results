# Proc-Spawner's corpus runs of 2026-12-02 (branch posix-first)

`corpus-work.tar.xz` (9.8 MB; 342 MB unpacked, 1,338 files) is the directory `corpus-work/` of the session that
made the runs, as it stood on 2026-12-02 at 20:11 UTC, when the runs ended, without `corpora/` (the pinned sources,
which `make corpora` in Proc-Spawner fetches again).  `CONTENTS.txt` lists its parts with sizes and the time of each
part's newest file (UTC).

These are the records behind the corpus counts of the documents on Proc-Spawner's branch `posix-first` since
2026-12-02: its `README.md`, "How close to dash and bash"; `doc/large-subset/large-subset-state.md`, section 7;
`doc/large-subset/large-subset-environment.md`, sections 1 to 3 and 9 to 12; `doc/large-subset/large-subset-match-raw.md`.
They replace, for that branch, the collection [`../2026-12-01-post-0.14/`](../2026-12-01-post-0.14/), which stays the
one behind the documents of `main`.  The snippets the parser rejects are not run here: their collections are the two
`2026-11-26-…` ones.

The records have the form, and the reports compare them by the rules, that the README of
[`../2026-11-17-post-0.12/`](../2026-11-17-post-0.12/README.md) describes ("The records", "How the reports compare the
shells"), with the key `shellspawn` and the stand-ins for every program a snippet calls, as in
[`../2026-12-01-post-0.14/`](../2026-12-01-post-0.14/README.md).  What differs from that collection is the code that ran:

- **The branch `posix-first`**: post-0.14 with Proc-Spawner's decision D7 (POSIX.1-2024 first, where dash and bash
  differ from it or from each other).  The executor follows POSIX.1-2024 where it departed from it before (known
  issue X98): for example `cd ""` is an error, `.` of a directory ends the shell, `kill` is looked up in `command -p`'s
  PATH.  The large parser also takes POSIX.1-2024's `$'...'`, `;&` in `case`, `read -d` and `cd -e` (known issue
  X100), so it accepts 56 more snippets.  And the second step of known issue X89 (ShellSpawn's own speed).
- **Redacted**, as the collections before it (Proc-Spawner's known issue X86): one line of `builtins.jsonl`, bash's
  output of `time find /`, lists the whole file system of the machine; in it the trees of three other repositories
  cloned there are each line replaced by `/home/user/private-repository`, and two identifiers of the session that
  made the runs by `ID-REMOVED`.  No other file differs from the runs as they ended.

What a reader of this repository alone is missing, and where it is: the repository's [`README.md`](../../README.md).

## What made it

- **The runs**: `make corpus-all` on Proc-Spawner's branch `posix-first`, at commit `c8492ca`, from an empty
  `corpus-work/`, as root, 4 workers, the spawn primitive as built (posix_spawn).  The parse results came from the
  stored scan (`OLDSCAN=`, `SCCACHE=`: reparsed, not rescanned).  `run.sh` is the script that started them,
  `all.log` their output, `heartbeat.txt` the machine's uptime every 30 seconds meanwhile.
  - The start, at 11:11:23 UTC.
  - The cloud container was reclaimed while `corpus-builtins` ran: the heartbeat's last line before the gap is
    13:16:54.
  - The restart, at 17:13:50 UTC, with the same `run.sh`; `all.log` marks it with a line.  The runner skips the
    snippets it has, so the base run (`run/`) and its logging run (`q/`) were only read again; `corpus-builtins`
    started over (it rewrites its file); the steps between, which only read those runs (the levels, the run
    report, the three-way calls), ran again; the steps after it ran once.  The run's `corpora/` were copied from the
    runs of 2026-12-01: the same pinned sources.
  - The end, at 20:11:18 UTC: `ALL DONE rc=0`, the last line of `all.log`.  No gap in the heartbeat but the one
    above.
- **The reports and records in the archive**: as the run's own tools made them.  Three things were remade
  afterwards (below); the archive holds none of the remade files.

## Remade afterwards

Reading the runs found a fault of the report tools, Proc-Spawner's known issue X104: since D7, ShellSpawn runs the
program `kill` from `command -p`'s PATH, past the runner's recorder, so the logging runs no longer showed it, and the
reports lost the calls of `kill`.  So, on `posix-first`:

- **Commit `596455e`** fixed the tools (`large-subset-threeway.pl`, `large-subset-matchreport.pl`): they take the calls
  of `kill` from the builtins log too.  The records that the runs write themselves were then made again from the
  stored logging runs, by their commands alone (calls run on their own, no snippet): the three-way database
  (`large-subset-threeway-db.jsonl`, `-threeway-differences.tsv`: 654 calls, 17 of them of `kill`, against 637 and 0
  as the run made them) and the three call databases of the match (`large-subset-match-calls.jsonl`, 408 calls;
  `-env-control-calls.jsonl`, 214, the same as the run made it; `-env-affects-shell-calls.jsonl`, 139).
- **Commit `8e96056`** added to Proc-Spawner's list of known differences (`large-subset-match-known.tsv`) the
  rulings D7 that the runs called for (below).
- **`make corpus-rereport`** then made every report and record again from these runs, without running a shell.
  The remade reports are not in the archive; the archive's `match.txt`, `match-raw.txt`, `threeway.txt` and the
  like are the run's own.  The remade records are in Proc-Spawner, `doc/large-subset/` (on `posix-first` since the
  commit that stamps them).

Which runs and which code made each of Proc-Spawner's records of the corpus runs is its file
`doc/large-subset/tools/large-subset-tables-used.tsv` (checked by its `t/records.t` in every `make test`): on
`posix-first`, for the records that come from a `make corpus-all`, it names this collection, the SHA-256 of
`corpus-work.tar.xz` (as in `SHA256SUMS`), and each record's SHA-256.

## What was run

- **The snippets**: the 40,465 that Proc-Spawner's large parser on `posix-first` accepts, 56 more than on `main` and
  none fewer (42 with `$'...'`, 11 with `read -d`, 2 with `;&`, 1 with `cd -e`): the rows of `samples.tsv` whose column
  `large` is 1.  `TL:` tldr 29,234, `NB:` NL2Bash 10,081, `SC:` ShellCheck's tests 1,032, `PB:` 49, `PS:` 43, `BC:` 26.
- **The steps of `make corpus-all`**, each as in the collection of 2026-11-17: the base run (`run/`) and its logging
  run (`q/`); the builtins alone (`builtins.jsonl`); the environment varied (`env/`); step 2 (`step2/`); step 3,
  control (`step3/`) and affects-shell (`step3-affects-shell/`); the races (`races/`); the end modes of K5
  (`endmodes/`); the match's logging runs (`match/`).
- **The races** ran nothing this time: no snippet was called chance by the code `race`, so `races/` holds one line.
  The one snippet so called in the runs of 2026-12-01, `TL:common/progress.md:20`, has had its own row in the list of
  known differences since (open, Proc-Spawner's known issue X2).

## The counts, in short

The match over every environment, as the run made it (`match.txt`): 38,545 snippets alike in every environment; 1,907
where ShellSpawn is not as both shells (legalized by rulings 1,679, awaiting decision A12 66, chance 79, not
legalized 83); 13 timeouts; 38,545 + 1,907 + 13 = 40,465.  Counted again after the remaking above: legalized 1,821,
awaiting A12 0, chance 48, not legalized 38, 1 of them an open item of Proc-Spawner's TODO; Proc-Spawner's records and
documents on `posix-first` give these.  The base run alone (`runreport.txt`, the same remade): ShellSpawn differs
where dash and bash agree in 14 snippets (12 `cd` with an empty operand, now an error, and 2 `printf -v`), chance 1,
messages worded as neither 60.

Against the runs of 2026-12-01 on `main` (38,523 alike, 1,873 not as both shells: legalized 1,719, awaiting A12 66,
chance 47, not legalized 41; 13 timeouts: `main`'s record, counted with `main`'s list of known differences), snippet by
snippet, from the two records `large-subset-match.tsv`:

- **The 56 newly accepted**: 24 alike; 31 legalized: 26 by rulings D7, as bash (25: `$'...'`, `read -d`, `;&`, `cd -e`,
  which dash 0.5.12 lacks; and `NB:6670`, `time cut -f50000000 -d$'\n' …`, with A5 for `time`), 2 by
  builtin-vs-coreutils (`echo -e`), 2 by B2 (`bind`), 1 by A4 (`read -rd $delim name`, a delimiter of several bytes);
  1 chance (`NB:6110`, `… | sort -R | …`).
- **The 66 awaiting A12** are legalized: on `posix-first` POSIX.1-2024 decides that case (XCU 2.6.1: `~` with `HOME`
  empty is one empty field, as bash), a ruling D7.  So are 3 not legalized before: a descriptor of two digits,
  `42>` (`NB:6724`, `SC:…:prop_checkBashisms47`; XCU 2.7), and `echo "${var%%$(x)}"` (XCU 2.6.2), which was open in
  Proc-Spawner's TODO.
- **D7's executor** changed the box of 15 legalized snippets and took 2 alike ones out (ShellSpawn now as POSIX.1-2024,
  each by a ruling D7): 13 `cd` with an empty operand from an empty expansion (`cd "$TAG"`; dash and bash take it as
  `cd .`), 2 of them, `NB:367` and `NB:368`, alike before; `cd ../../.../..` (dot-dot after a name that is no
  directory); and 3 `.` of a directory, in the setups that make the file a directory.
- **Chance and races**: 3 left the chance ones and are alike (`NB:1168` and `NB:6819`, all three agreed this time;
  `TL:linux/ttyplot.md:12`, the race of `echo` and the stand-in); 2 alike ones became chance (`NB:6406`, `cat … | tee -a
  …`; `NB:9680`, `echo "fifo forever" | cat - fifo | tee fifo`, where dash and bash looped in this base
  run), and 1 legalized one (`NB:9729`, `echo $(date) "1" | tee -a log.csv`, by its code `time`: in the setup where `date`'s stand-in prints a
  pattern, bash saw the file `tee` makes in the runs of 2026-12-01, ShellSpawn in these); `NB:195`,
  `find ./* | cpio -o > arch.cpio`, alike before, is now as dash in the base run, by the same kind of race, legalized
  by A5.
- **The calls of `kill`**: 30 snippets that call the program `kill` are legalized by builtin-vs-coreutils, as on
  `main`, only through the remaking above; the run's own `match.txt` counts 29 of them chance and 1 not legalized.
- So 1,719 + 31 + 66 + 3 + 2 + 1 − 1 = 1,821 legalized, 47 + 1 − 3 + 2 + 1 = 48 chance, 41 − 3 = 38 not legalized, and
  38,523 + 24 + 3 − 2 − 2 − 1 = 38,545 alike.

What each count means, and the snippets behind the changes: Proc-Spawner's documents above on `posix-first`, and its
`Changes`, under post-0.14.

## What varies from run to run

In the match, 2 snippets came out unstable (their two runs of dash and bash in one environment differ), both known
chance: `NB:6259`, `seq 10 | xargs -P4 -I'{}' echo '{}'`, and `NB:685`, `yes 123456789 | grep --line-buffered . | {
head -n 1; head …`.  In the runs of 2026-12-01 they were two others, `NB:5776` and `SC:Analytics.hs:
prop_checkRedirectToSame2`, which are chance here too.  The races step ran nothing (above).

## Checked

- 2026-12-02, after packing: the archive unpacked into a clean worktree of Proc-Spawner's `posix-first` at commit
  `794ed35` (after `596455e` and `8e96056`); in it, the five records that the runs write themselves, as remade above
  (`large-subset-threeway-db.jsonl`, `-threeway-differences.tsv`, `-match-calls.jsonl`, `-env-control-calls.jsonl`,
  `-env-affects-shell-calls.jsonl`); `perl Makefile.PL && make`; then `make corpus-rereport` (7½ minutes), which makes
  every other report and record again from the stored runs without running a shell.  The 11 records it writes
  (`large-subset-provenance.tsv`, `-step3.tsv`, `-run-differences.tsv`, `-builtins-differences.tsv`,
  `-env-variants.tsv`, `-env-control.tsv`, `-env-affects-shell.tsv`, `-env-races.tsv`, `-endmodes.tsv`, `-match.tsv`,
  `-env-setups.tsv`) came out byte for byte as the remaking in the session that made the runs had written them.
  `t/parser/large-subset-shells.tsv`, which `make corpus-all` also writes, is not made from these runs (the parser's
  tests in the shells, `make corpus-shells`).
- Its reports in `corpus-work/` had the same lines as that session's, in another order where lines tie (Perl's hash
  order) in `builtins.txt`, `runreport-x.txt` and three of `env/cmp-*.txt`; `blocks.jsonl` (no record reads it) differs
  in its order and in 9 texts that show the address of a Perl reference (`ARRAY(0x…)`, a fault of
  `large-subset-blocks.pl`, Proc-Spawner's known issue X106); `builtins.jsonl` by the redaction above.
- `SHA256SUMS` holds the archive's SHA-256.

## Using it

From Proc-Spawner's directory, on `posix-first`, at the commit that stamps these records or later: `tar -xJf
.../corpus-work.tar.xz` gives `corpus-work/`; `make corpora` fetches the pinned sources into `corpus-work/corpora/` if a
step needs them.  The reports can then be made again without running anything (`make corpus-rereport`, as root, after
`perl Makefile.PL && make`, which `large-subset-builtins.pl` needs).  The runs themselves need root, the users `rc0` to
`rc3`, and `/runcompare` (Proc-Spawner's `doc/test-pools.md`, section 0).
