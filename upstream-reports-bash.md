# Possible bugs of bash 5.3

Thirteen places where bash seems to contradict POSIX, its own manual, or itself.  All thirteen are in the latest
release, bash 5.3 with its patches up to 20 (5.3.20), and in the development version (branch `devel`, commit `edeabcf`
of 2026-11-17, version 5.4-devel).  All but case 11 are also in Ubuntu's bash 5.2.21 (package 5.2.21-2ubuntu4, Ubuntu
24.04), with which the first seven were found.  The dash report is
[`upstream-reports-dash.md`](upstream-reports-dash.md).

**This file has changed since it was sent to the mailing list** (the version sent, of 2026-11-27:
<https://github.com/ilyaz-ai/Proc-Spawner-results/blob/f6b8610876525ef743f52e2fc9c1054e0e8be1ca/upstream-reports-bash.md>): case 2 corrected, cases 6 to 13 added, the section "Fixed in bash 5.3" removed.  What changed, and why:
["Changes since it was sent"](#changes-since-it-was-sent), at the end.

**Configuration**, as `bashbug` of bash 5.3.20 fills it in on the machine of the runs:

```
Configuration Information [Automatically generated, do not change]:
Machine: x86_64
OS: linux-gnu
Compiler: gcc
Compilation CFLAGS: -g -O2
uname output: Linux vm 6.18.44-fc-v880 #1 SMP PREEMPT_DYNAMIC @0 x86_64 x86_64 x86_64 GNU/Linux
Machine Type: x86_64-pc-linux-gnu

Bash Version: 5.3
Patch Level: 20
Release Status: release
```

bash 5.3.20 was built there from the branch `master` of <https://git.savannah.gnu.org/git/bash.git> (commit
`9c46586`, "Bash-5.3 patch 20"), with `./configure --without-bash-malloc` and gcc 13.3.0 (Ubuntu 13.3.0-6ubuntu2~24.04.1),
on Ubuntu 24.04 in a container; 5.4-devel the same way from the branch `devel`.

**Where they come from.**  The Perl module Proc::ShellSpawn, of the CPAN distribution Proc-Spawner
(<https://metacpan.org/dist/Proc-Spawner>), runs shell text itself.  To test it, 41,952 snippets of shell text, taken
from public collections, were run in bash in its POSIX mode (`bash --posix -c TEXT`), in dash 0.5.12 (`dash -c TEXT`)
and in the module, each in a fresh directory, as an unprivileged user, for at most 5 seconds, and the results compared.
The runs are in this repository, <https://github.com/ilyaz-ai/Proc-Spawner-results>.  Every place where bash and dash
differed was read, and the cases below are the ones a dialect difference does not explain.  (Case 7 came another way: from test strings with which the module's handling of characters of
more than one byte was compared with bash; it has no snippets.  Cases 8 to 13 came from the module's tests of what POSIX.1-2024 asks: 242 strings of shell text, each with the result the standard gives.  On 2026-12-04 these were run through bash and dash, every string in which a shell differed was read, and for each kind of difference that the standard's text decides a short command was written for this report; these cases have no snippets either.)  A snippet's ID names its
collection (`NB:` NL2Bash, `SC:` ShellCheck's test cases) and where in it the snippet is (an item's number or a
test's name); its text is in the file `samples.jsonl`
of the collections
[`proc-spawner/2026-11-22-post-0.13/`](https://github.com/ilyaz-ai/Proc-Spawner-results/tree/main/proc-spawner/2026-11-22-post-0.13)
and
[`proc-spawner/2026-11-26-post-0.13-rejected/`](https://github.com/ilyaz-ai/Proc-Spawner-results/tree/main/proc-spawner/2026-11-26-post-0.13-rejected).

**Checked.**  Each command below was run on 2026-11-27, in an empty directory, with bash 5.3.20 and dash 0.5.13.6 (the
latest releases, built from source), and printed what is shown (`$` starts a command; `[status N]` is the exit status
of that whole command line).  bash 5.4-devel printed the same, and so did Ubuntu's bash 5.2.21 and dash 0.5.12, apart
from the wording of one message in section 1.  All use `bash --posix`, except where `bash` alone is shown.  The
rules are quoted from the texts listed under "Sources".  Case 7 was run on 2026-12-04 instead: with bash 5.3.20 and 5.4-devel built again from the same two commits, the same way, with dash 0.5.13.6 built again from its tag `v0.5.13.6`, and with Ubuntu's bash 5.2.21 and dash 0.5.12.  Cases 8 to 13 were run on 2026-12-05, with the same builds; bash 5.4-devel and Ubuntu's bash 5.2.21 printed the same as bash 5.3.20, apart from case 11 (5.2.21 does it right) and the spacing of one line in case 13, and Ubuntu's dash 0.5.12 the same as dash 0.5.13.6.

**Intended?** is an estimate of the probability that the behaviour is deliberate, or allowed by the standard: a
judgement from the wording of the standard and of the manual, and from whether bash behaves the same way elsewhere.  It
is not a measurement.

How to use the table: copy a row's command as one line and run it in bash, in a new empty directory (row 1 writes the file `s.sh` there, row 10 the directory `d`; `DIR` in an output stands for that directory).  The column "bash prints" is what that command printed on 2026-11-27 with bash 5.3.20 and dash 0.5.13.6
found first on `PATH` (their directory before `/usr/bin`); the column "dash prints" is what the same command printed with every `bash --posix` replaced by
`dash`.  (Row 7 was run on 2026-12-04; in it Ubuntu's dash 0.5.12 prints 3 where dash 0.5.13.6 prints 2: section 7.)  bash 5.4-devel, and Ubuntu's bash 5.2.21 and dash 0.5.12, printed the same in every row.  The output columns show standard output and standard error together (as with `2>&1`), one output line per line.  Each `echo $?` prints the exit status of the command just before it.  The number of each row
links to a section with more detail and the rules quoted in full.

| # | Run this, in an empty directory | bash prints | dash prints | Why it looks wrong | Snippets | Intended? |
|---|---|---|---|---|---|---|
| [1](#1-a-fatal-error-in--c-ends-the-shell-with-status-127) | `bash --posix -c 'echo ${x?}; echo after'; echo $?; echo 'echo ${x?}; echo after' > s.sh; bash --posix s.sh; echo $?` | <code>bash: line 1: x: parameter not set</code><br><code>127</code><br><code>s.sh: line 1: x: parameter not set</code><br><code>1</code> | <code>dash: 1: x: parameter not set</code><br><code>2</code><br><code>s.sh: 1: x: parameter not set</code><br><code>2</code> | POSIX 2.8.2: a command that fails in expansion has status 1 to 125; 127 means "not found". The same text in a file gives 1 | 16 in all, among them `NB:4769`, `SC:Analytics.hs:prop_checkUnassignedReferences35`, `SC:Checks/Commands.hs:prop_checkExportedExpansions4` | 10% |
| [2](#2-shift-3-does-not-end-the-shell) | `bash --posix -c 'shift 3; echo after'; echo $?` | <code>bash: line 1: shift: 3: shift count out of range</code><br><code>after</code><br><code>0</code> | <code>dash: 1: shift: can't shift that many</code><br><code>2</code> | bash's manual, POSIX mode item 24: a special builtin's error ends a non-interactive shell (`export`'s error does since 5.3). POSIX's own page of `shift` allows going on with a non-zero status, as bash does (corrected 2026-12-01) | probes `shiftover`, `exportbad`; `NB:9215`, `SC:Checks/Commands.hs:prop_checkExportedExpansions2` | 60% |
| [3](#3--ai--with-i-empty-two-messages-and-success) | `bash --posix -c 'i=; echo $(( a[$i] ))'; echo $?` | <code>bash: line 1: a[]: bad array subscript</code><br><code>bash: line 1: a[]: bad array subscript</code><br><code>0</code><br><code>0</code> | <code>dash: 1: arithmetic expression: expecting EOF: " a[] "</code><br><code>2</code> | One error, two messages, and the expansion succeeds | `SC:Analytics.hs:prop_checkArithmeticDeref6` | 25% |
| [4](#4-a-1-of-an-empty-array-a-message-and-success) | `bash --posix -c 'a=(); echo "[${a[-1]}]"'; echo $?` | <code>bash: line 1: a: bad array subscript</code><br><code>[]</code><br><code>0</code> | <code>dash: 1: Syntax error: "(" unexpected</code><br><code>2</code> | An error message, yet the expansion and the command succeed | `NB:4741` | 70% |
| [5](#5-set----cannot-restore-the-options) | `bash --posix -c 'set -"$-"; echo after'; echo $?` | <code>bash: line 1: set: -c: invalid option</code><br><code>set: usage: set [-abefhkmnptuvxBCEHPT] [-o option-name] [--] [-] [arg ...]</code><br><code>2</code> | <code>after</code><br><code>0</code> | Allowed by POSIX 2.5.2, but the common way of saving and restoring the options, `set -"$-"`, fails and ends the shell | `SC:Checks/ShellSupport.hs:prop_checkBashisms89` | 85% |
| [6](#6-vword-with-v-empty-does-not-expand-word) | `bash --posix -c 'unset v y; : "${v%${y=1}}"; echo "y=${y-unset}"; v=; : "${v%${y=1}}"; echo "y=${y-unset}"'; echo $?` | <code>y=unset</code><br><code>y=unset</code><br><code>0</code> | <code>y=unset</code><br><code>y=1</code><br><code>0</code> | POSIX.1-2024 2.6.2: in `%`, `%%`, `#` and `##` "the word shall be expanded to produce a pattern", whatever the parameter's state; bash skips it when `v` is unset or empty (row 6 was added on 2026-12-01) | `SC:Analytics.hs:prop_checkUnquotedParameterExpansionPattern2` | 40% |
| [7](#7-an-ifs-character-of-more-than-one-byte-next-to-a-blank-is-taken-apart) | `LC_ALL=C.UTF-8 bash --posix -c 'e=$(printf "\303\251"); IFS="$e "; x="a $e b"; set -- $x; echo $#; IFS=": "; x="a : b"; set -- $x; echo $#'; echo $?` | <code>3</code><br><code>2</code><br><code>0</code> | <code>2</code><br><code>2</code><br><code>0</code><br>(dash 0.5.13.6 takes `é` as one character; Ubuntu's dash 0.5.12 goes by bytes and prints 3 first) | In a UTF-8 locale `$e` is `é`, one character of two bytes. POSIX 2.6.5: an `IFS` character that is not white space, with the `IFS` white space next to it, is one delimiter, so `a é b` has 2 fields, as `a : b` has. bash makes 3; elsewhere it takes `é` as one character (section 7) (row 7 was added on 2026-12-04) | none: test strings, not corpus snippets | 5% |
| [8](#8-an-expansion-error-in-the-here-document-of-a-program-does-not-end-the-shell) | `bash --posix -c "$(printf 'set -u\ncat <<E\n$x\nE\necho after\n')"; echo $?` | <code>bash: line 2: x: unbound variable</code><br><code>after</code><br><code>0</code> | <code>dash: 2: x: parameter not set</code><br><code>after</code><br><code>0</code> | POSIX 2.8.1: an expansion error ends a non-interactive shell; with a built-in (`read`) in place of `cat` the same error does end bash (but see the section: the table's rows for redirection errors) (row 8 was added on 2026-12-05) | none: a test of the module | 40% |
| [9](#9-the-errors-of-break-0-and-of--given-a-directory-do-not-end-the-shell) | `bash --posix -c 'for i in 1; do break 0; echo in; done; echo after'; echo $?` | <code>bash: line 1: break: 0: loop count out of range</code><br><code>after</code><br><code>0</code> | <code>dash: 1: break: Illegal number: 0</code><br><code>2</code> | POSIX 2.8.1 and bash's manual, POSIX mode item 24: a special built-in's error ends a non-interactive shell. Unlike `shift` (case 2), the pages of `break` and `.` give no leave to go on (row 9 was added on 2026-12-05) | none: a test of the module | 30% |
| [10](#10-a-file-on-path-that-is-not-executable-gives-status-126) | `mkdir d; : > d/prog; bash --posix -c 'PATH=$PWD/d:$PATH; prog; echo "st=$?"'; echo $?` | <code>bash: line 1: DIR/d/prog: Permission denied</code><br><code>st=126</code><br><code>0</code> | <code>dash: 1: prog: Permission denied</code><br><code>st=127</code><br><code>0</code> | XBD 8.3: `PATH` finds only executable files, and POSIX 2.9.1.4: "If the search is unsuccessful, the command shall fail with an exit status of 127" (row 10 was added on 2026-12-05) | none: a test of the module | 90% |
| [11](#11-test--t-abc-is-an-error-since-53) | `bash --posix -c 'test -t abc; echo "st=$?"'; echo $?` | <code>bash: line 1: test: abc: integer expected</code><br><code>st=2</code><br><code>0</code> | <code>dash: 1: test: Illegal number: abc</code><br><code>st=2</code><br><code>0</code> | POSIX `test -t`: "False if file_descriptor is not a valid file descriptor number": status 1 and no message, which is what bash 5.2.21 gives (row 11 was added on 2026-12-05) | none: a test of the module | 40% |
| [12](#12-getopts-with-optind-read-only-writes-a-message-and-reports-success) | `bash --posix -c 'readonly OPTIND; getopts ab o -a; echo "st=$? o=$o"'; echo $?` | <code>bash: line 1: OPTIND: readonly variable</code><br><code>st=0 o=a</code><br><code>0</code> | <code>dash: 1: getopts: OPTIND: is read only</code><br><code>st=2 o=</code><br><code>0</code> | POSIX.1-2024 `getopts`: an error in setting `OPTIND`, `OPTARG` or the named variable "shall result in a return value greater than one" (row 12 was added on 2026-12-05) | none: a test of the module | 35% |
| [13](#13-wait--gives-0-after-jobs-has-reported-the-job-as-done) | `bash --posix -c 'sleep 0 & sleep 0.5; jobs; wait $!; echo "st=$?"'; echo $?` | <code>[1]+  Done                       sleep 0</code><br><code>st=0</code><br><code>0</code> | <code>[1] + Done                       </code><br><code>st=127</code><br><code>0</code> | POSIX `jobs`: when it reports a job's end, "the shell shall remove ... the associated process ID from the list of those known", and `wait` for an unknown process ID gives 127 (row 13 was added on 2026-12-05) | none: a test of the module | 45% |

## 1. A fatal error in `-c` ends the shell with status 127

```
$ bash --posix -c 'echo ${x?}; echo after'
bash: line 1: x: parameter not set
[status 127]
$ bash --posix -c 'set -u; echo $y; echo after'
bash: line 1: y: unbound variable
[status 127]
$ bash --posix -c 'echo $((4/0)); echo after'
bash: line 1: 4/0: division by 0 (error token is "0")
[status 127]
$ bash --posix -c 'echo ${foo$n}; echo after'
bash: line 1: ${foo$n}: bad substitution
[status 127]
$ bash --posix -c 'echo a $(;) b; echo after'
bash: -c: line 1: syntax error near unexpected token `;' while looking for matching `)'
bash: -c: line 1: `echo a $(;) b; echo after'
[status 127]
```

The same error in a script file, on standard input or in a subshell gives 1:

```
$ printf 'echo ${x?}; echo after\n' > s.sh
$ bash --posix s.sh
s.sh: line 1: x: parameter not set
[status 1]
$ bash --posix -s < s.sh
bash: line 1: x: parameter not set
[status 1]
$ bash --posix -c '(echo ${x?}); echo "subshell: $?"'
bash: line 1: x: parameter not set
subshell: 1
[status 0]
```

Without `--posix`, `bash -c 'echo ${x?}'` also ends with 127; `bash -c 'echo $((4/0)); echo after'` ends with 1.
dash ends with 2 in every case above (the same commands with `dash` in place of `bash --posix`).  127 is the status of a command that is not found; here every command was
found.

POSIX.1-2017, 2.8.2 Exit Status for Commands: "If a command fails during word expansion or redirection, its exit
status shall be between 1 and 125 inclusive."  `sh`, EXIT STATUS: "1-125 A non-interactive shell detected an error
other than command_file not found or executable, including but not limited to syntax, redirection, or variable
assignment errors"; "127 A specified command_file could not be found by a non-interactive shell."

Snippets (16, each ending with 127 in bash): `NB:4769` (`echo $[4/0] || exit $?`),
`SC:Analytics.hs:prop_checkUnassignedReferences35` (`echo ${arr[foo-bar]:?fail}`),
`SC:Checks/Commands.hs:prop_checkExportedExpansions4` (`export ${foo?}`), `SC:Checks/ShellSupport.hs:prop_checkBashisms93`,
`SC:Checks/ShellSupport.hs:prop_checkMultiDimensionalArrays5`, and the bad substitutions
`SC:Analytics.hs:prop_checkBadParameterSubstitution1`, `SC:Analytics.hs:prop_checkBadParameterSubstitution4`,
`SC:Analytics.hs:prop_checkBadParameterSubstitution6`, `SC:Analytics.hs:prop_checkBadParameterSubstitution7`,
`SC:Analytics.hs:prop_checkBadParameterSubstitution8`, `SC:Analytics.hs:prop_checkBadParameterSubstitution10`,
`SC:Analytics.hs:prop_checkBadParameterSubstitution11`,
`SC:Analytics.hs:prop_checkExpansionWithRedirection3`, `SC:Analytics.hs:prop_checkUnassignedReferences28`,
`SC:Analytics.hs:prop_checkUnsupported5`, `SC:Analytics.hs:prop_checkUnsupported6`.  Intended: 10%.

## 2. `shift 3` does not end the shell

```
$ bash --posix -c 'shift 3; echo after'
bash: line 1: shift: 3: shift count out of range
after
[status 0]
$ bash --posix -c 'set -o nosuch; echo after'
bash: line 1: set: nosuch: invalid option name
[status 2]
```

`shift` is a special builtin, as `set` is; the error of `set` ends the shell, the error of `shift` does not.  dash
ends the shell in both.  (The error of `export`, another special builtin, ends the shell since bash 5.3.)

bash's manual, "Bash POSIX Mode", item 24: "If a POSIX special builtin returns an error status, a non-interactive
shell exits."  POSIX itself allows what bash does here.  2.8.1 Consequences of Shell Errors says, for a
non-interactive shell, "Special built-in utility error: shall exit", but the page of `shift` is more specific
(POSIX.1-2024, `shift`, EXIT STATUS): "If the n operand is invalid or is greater than "$#", this may be treated as an
error and a non-interactive shell may exit; if the shell does not exit in this case, a non-zero exit status shall be
returned and a warning message shall be written to standard error."  bash does the latter (status 1, and the
message), so this case is only that bash contradicts its own manual, and that it treats `shift` unlike `set` and,
since 5.3, `export`.

Seen first in a probe run in both shells, the first command above.  The corpus snippets with such an error end at it,
so they show the message but not whether the shell goes on: `NB:9215` (`shift [n]`).  Intended: 60% (allowed by POSIX).

## 3. `$(( a[$i] ))` with `i` empty: two messages, and success

```
$ bash --posix -c 'i=; echo $(( a[$i] )); echo "st=$?"'
bash: line 1: a[]: bad array subscript
bash: line 1: a[]: bad array subscript
0
st=0
[status 0]
$ bash --posix -c 'i=; (( a[$i] )); echo "st=$?"'
bash: line 1: a[]: bad array subscript
bash: line 1: a[]: bad array subscript
st=1
[status 0]
```

One error gives two messages, and the expansion that reports it succeeds (0), where other arithmetic errors, such as
`$((4/0))` in item 1, end the shell.  No rule in the manual; inconsistent with the rest of bash.

Snippet: `SC:Analytics.hs:prop_checkArithmeticDeref6` (`(( a[$i] ))`).  Intended: 25%.

## 4. `${a[-1]}` of an empty array: a message, and success

```
$ bash --posix -c 'a=(); echo "[${a[-1]}]"; echo "st=$?"'
bash: line 1: a: bad array subscript
[]
st=0
[status 0]
```

An error is reported, and the expansion and the command succeed.  Arrays are not POSIX; the manual describes negative
subscripts ("an index of -1 references the last element") but not this case.

Snippet: `NB:4741` (`cd "${dirs[-1]}"`).  Intended: 70%.

## 5. `set -"$-"` cannot restore the options

```
$ bash --posix -c 'echo "[$-]"; set -"$-"; echo "st=$?"'
[hBc]
bash: line 1: set: -c: invalid option
set: usage: set [-abefhkmnptuvxBCEHPT] [-o option-name] [--] [-] [arg ...]
[status 2]
```

Under `-c`, `$-` holds `c`, which `set` refuses; since `set` is a special builtin, the shell ends.  So a script that
saves `$-` and restores it with `set` fails under `bash -c`.  (dash's `$-` is empty there: `dash -c 'echo "[$-]"'`
prints `[]`.)  Allowed: POSIX.1-2017, 2.5.2, `-`: "Expands to the current option flags (the single-letter option names
concatenated into a string) as specified on invocation, by the set special built-in command, or implicitly by the
shell"; bash's manual says the same, and neither promises that `set` takes them back.

Snippet: `SC:Checks/ShellSupport.hs:prop_checkBashisms89` (`opts=$-; set -"$opts"`).  Intended: 85%.

## 6. `${v%word}` with `v` empty does not expand `word`

```
$ bash --posix -c 'v=; : "${v%$(echo ran >&2)}"; echo after'
after
$ bash --posix -c 'v=abc; : "${v%$(echo ran >&2)}"; echo after'
ran
after
$ bash --posix -c 'v=; : "${v##${y=1}}"; echo "y=${y-unset}"'
y=unset
```

The same with `%%`, `#` and `##`, and without `--posix`: when `v` is unset or empty, bash does not expand the word, so
its command substitutions and assignments do not happen; only when `v` is not empty does it.  dash skips the word only
when `v` is unset ([its report](upstream-reports-dash.md), section 12).

POSIX.1-2024, XCU 2.6.2 Parameter Expansion: "In addition, a parameter expansion can be modified by using one of the
following formats.  In each case that a value of word is needed (based on the state of parameter, as described
below), word shall be subjected to tilde expansion, parameter expansion, command substitution, arithmetic expansion,
and quote removal.  If word is not needed, it shall not be expanded."  And for each of the four forms, for example:
"`${parameter%[word]}` Remove Smallest Suffix Pattern.  The word shall be expanded to produce a pattern.  The
parameter expansion shall then result in parameter, with the smallest portion of the suffix matched by the pattern
deleted."  Unlike `${parameter:-word}` and the other forms above them, whose descriptions say for which states of
parameter word is used, these four say that word is expanded, whatever parameter's state.  Only side effects of
word show the difference (a command substitution, an assignment `${y=...}`, arithmetic `$((i+=1))`); the value of
the expansion is the same either way.

Snippet: `SC:Analytics.hs:prop_checkUnquotedParameterExpansionPattern2` (`echo "${var%%$(x)}"`), whose difference
showed in the runs of
[`proc-spawner/2026-12-01-post-0.14/`](https://github.com/ilyaz-ai/Proc-Spawner-results/tree/main/proc-spawner/2026-12-01-post-0.14),
where the program `x` got a stand-in that logs its calls.  Intended: 40% (a shortcut: from an empty value there is
nothing to remove).

## 7. An `IFS` character of more than one byte next to a blank is taken apart

In a UTF-8 locale.  `e` is set to `é`, one character of two bytes (octal 303 251), with `printf`, so that the commands
can be pasted whatever the terminal's character set.

```
$ LC_ALL=C.UTF-8 bash --posix -c 'e=$(printf "\303\251"); IFS="$e "; x="a $e b"; set -- $x; echo "$#: <$1> <$2> <$3>"'
3: <a> <> <b>
$ LC_ALL=C.UTF-8 bash --posix -c 'IFS=": "; x="a : b"; set -- $x; echo "$#: <$1> <$2> <$3>"'
2: <a> <b> <>
$ LC_ALL=C.UTF-8 bash --posix -c 'e=$(printf "\303\251"); IFS="$e "; x="a$e b"; set -- $x; echo "$#: <$1> <$2> <$3>"'
2: <a> <b> <>
$ LC_ALL=C.UTF-8 bash --posix -c 'e=$(printf "\303\251"); IFS="$e"; x="a$e${e}b"; set -- $x; echo "$#: <$1> <$2> <$3>"'
3: <a> <> <b>
```

`read` splits its line the same way (`od -c` shows the bytes: 251 alone is the second byte of `é`):

```
$ LC_ALL=C.UTF-8 bash --posix -c 'e=$(printf "\303\251"); printf "x $e y\n" | { IFS="$e " read a b; echo "<$a> <$b>" | od -An -c; }'
   <   x   >       < 251       y   >  \n
$ LC_ALL=C.UTF-8 bash --posix -c 'printf "x : y\n" | { IFS=": " read a b; echo "<$a> <$b>"; }'
<x> <y>
```

With `IFS` holding `é` and a space, `a é b` has one delimiter between `a` and `b`: the `é` together with the spaces
around it.  bash makes two delimiters of it, so an empty field appears between `a` and `b` (first command; with `:`
in place of `é`, the second command, there are 2 fields).  In `read` the second byte of `é` is left at the start of
`b`: a byte that is no character.  It happens only when a blank of `IFS` comes just before the `é`: with no blank
before it (third command) the result is right, and with `é` alone in `IFS` (fourth command) two `é` in a row give one
empty field, where taking `é` as two bytes would give three.  So bash does know `é` as one character.  Without
`--posix` the same.  dash 0.5.13.6 does all of this right: it prints 2 and 2 for the table's command, and `<x> <y>` for the
`read` command above.  (Ubuntu's dash 0.5.12 goes by bytes in every locale: there `é` is two delimiters, and the
table's command prints 3 and 2.)

Where, in bash's source (`subst.c` of bash 5.3.20, commit `9c46586`; the same lines are in `devel`, commit `edeabcf`):
`list_string`, which splits fields, and `get_word_from_string`, which `read` uses.  Both step over the separator that
ends a word with `ADVANCE_CHAR`, one character.  But when that separator was `IFS` white space and an `IFS` character
that is not white space follows, they step over it with `sindex++`, one byte (lines 3243 to 3245 and 3347 to 3349).
The comment at that place cites the rule: "An IFS character that is not IFS white space, along with any adjacent IFS
white space, shall delimit a field."

POSIX.1-2017, 2.6.5 Field Splitting: "The shell shall treat each character of the IFS as a delimiter and use the
delimiters as field terminators"; and, in its item 3, an `IFS` character that is not `IFS` white space, "along with
any adjacent IFS white space, shall delimit a field."  POSIX.1-2024 words the section as an algorithm, with the same
result; its delimiter is "A byte sequence in the input which resulted from an expansion and which forms an IFS
character that is not IFS white space", so a character of several bytes is one delimiter.

Snippets: none.  It was found on 2026-12-04 with test strings, while the module's own handling of characters of more
than one byte was compared with bash.  Intended: 5%.

## 8. An expansion error in the here-document of a program does not end the shell

```
$ bash --posix -c 'set -u; cat <<E
$x
E
echo after'
bash: line 1: x: unbound variable
after
[status 0]
$ bash --posix -c 'set -u; read v <<E
$x
E
echo after'
bash: line 1: x: unbound variable
[status 127]
```

The shell expands `$x` in the text of a here-document; `x` is not set, under `set -u`.  When the here-document feeds a
program (`cat`), bash writes the message and goes on.  When it feeds a built-in (`read`), the same error ends the
shell (with 127: case 1).  One error, two outcomes.  dash goes on in both ([its report](upstream-reports-dash.md),
case 14).

POSIX 2.8.1 Consequences of Shell Errors, the table, in both editions: "Expansion error": a non-interactive shell
"shall exit".  A second reading is possible: a here-document is a redirection, and the same table says "shall not
exit" for a "Redirection error with other utilities (not special built-ins)", which `cat` and `read` both are.  By the
first reading bash is wrong for `cat`, by the second for `read`.

Snippets: none (the command comes from the module's own tests; see "Where they come from").  Intended: 40%.

## 9. The errors of `break 0` and of `.` given a directory do not end the shell

```
$ bash --posix -c 'for i in 1; do break 0; echo in; done; echo after'
bash: line 1: break: 0: loop count out of range
after
[status 0]
$ mkdir d
[status 0]
$ bash --posix -c '. ./d; echo "after $?"'
bash: line 1: .: ./d: is a directory
after 1
[status 0]
$ bash --posix -c '. ./nope; echo "after $?"'
bash: line 1: ./nope: No such file or directory
[status 1]
```

`break` and `.` are special built-ins.  `break 0` is an error (the number must be 1 or more), and so, by this reading,
is a directory given to `.`: it has no commands to read, and bash itself reports it.  In both, bash writes a message
and goes on (`break 0` still leaves the loop, so `in` is not printed).  For a file that does not exist (the last
command) bash does end the shell.  dash ends the shell at `break 0`, with status 2.

POSIX 2.8.1, the table, in both editions: "Special built-in utility error": a non-interactive shell "shall exit".
`break`, EXIT STATUS: ">0 The n value was not an unsigned decimal integer greater than or equal to 1."  bash's manual,
"Bash POSIX Mode", item 24: "If a POSIX special builtin returns an error status, a non-interactive shell exits."  This
is the family of case 2; there the page of `shift` lets the shell go on, and the pages of `break` and `.` have no such
sentence.

Snippets: none (the command comes from the module's own tests; see "Where they come from").  Intended: 30%.

## 10. A file on `PATH` that is not executable gives status 126

```
$ mkdir d; : > d/prog
[status 0]
$ bash --posix -c 'PATH=$PWD/d:$PATH; prog; echo "st=$?"'
bash: line 1: DIR/d/prog: Permission denied
st=126
[status 0]
```

The only file named `prog` in the directories of `PATH` has no permission to execute (`DIR` stands for the directory
the commands ran in).  126 is the status of a command that was found and could not be run, 127 that of a command that
was not found.  dash returns 127 here, with the message "Permission denied" ([its report](upstream-reports-dash.md),
case 10).

POSIX.1-2024, XBD 8.3, `PATH`: the directories are searched "until an executable file with appropriate execution
permissions is found."  XCU 2.9.1.4 (2.9.1.1 in POSIX.1-2017): "If the search is unsuccessful, the command shall fail
with an exit status of 127".  bash has done this for a long time, and its status tells that the file exists and cannot
be run: very likely deliberate.

Snippets: none (the command comes from the module's own tests; see "Where they come from").  Intended: 90%.

## 11. `test -t abc` is an error since 5.3

```
$ bash --posix -c 'test -t abc; echo "st=$?"'
bash: line 1: test: abc: integer expected
st=2
[status 0]
```

`test -t N` asks whether file descriptor number N is a terminal.  Given what is no number, bash 5.3.20 and 5.4-devel
write a message and return 2, the status of an error.  Ubuntu's bash 5.2.21 prints only `st=1`, "false", which is what
the standard asks.  dash returns 2 as well ([its report](upstream-reports-dash.md), case 20).

POSIX `test`, `-t file_descriptor`, in both editions: "True if file descriptor number file_descriptor is open and is
associated with a terminal. False if file_descriptor is not a valid file descriptor number, or if file descriptor
number file_descriptor is not open, or if it is open but is not associated with a terminal."

Snippets: none (the command comes from the module's own tests; see "Where they come from").  Intended: 40%.

## 12. `getopts` with `OPTIND` read-only writes a message and reports success

```
$ bash --posix -c 'readonly OPTIND; getopts ab o -a; echo "st=$? o=$o"'
bash: line 1: OPTIND: readonly variable
st=0 o=a
[status 0]
```

`getopts` keeps its place in the variable `OPTIND`, which is read-only here, so it cannot set it.  bash writes a
message, and `getopts` still returns 0.  In dash `getopts` returns 2, and the script prints `st=2 o=`.

POSIX.1-2024, `getopts`: "An error in setting any of these variables (such as if name has previously been marked
readonly) shall be considered an error of getopts processing, and shall result in a return value greater than one."
("These variables" are `OPTIND`, `OPTARG` and the variable named in the command.)

Snippets: none (the command comes from the module's own tests; see "Where they come from").  Intended: 35%.

## 13. `wait $!` gives 0 after `jobs` has reported the job as done

```
$ bash --posix -c 'sleep 0 & sleep 0.5; jobs; wait $!; echo "st=$?"'
[1]+  Done                       sleep 0
st=0
[status 0]
```

A background command ends; `jobs` reports it as done (the first line; bash 5.2.21 puts fewer spaces into it); then the
script waits for its process ID.  After the report the shell should not know the process any more, and `wait` should
give 127.  bash gives 0.  dash gives 127.

POSIX `jobs`, in both editions: "When jobs reports the termination status of a job, the shell shall remove the job
from the background jobs list and the associated process ID from the list of those "known in the current shell
execution environment"".  `wait`: "If one or more pid operands are specified that represent unknown process IDs, wait
shall treat them as if they were known process IDs that exited with exit status 127."  That the command is a job here,
in a shell without job control: POSIX.1-2024 2.9.3.1: "If job control is disabled, the AND-OR list may become a
non-job-control background job, in which case a job number shall be assigned to it"; bash assigns one (the `[1]`).

Snippets: none (the command comes from the module's own tests; see "Where they come from").  Intended: 45%.

## Changes since it was sent

The version sent to the mailing list is that of 2026-11-27:
<https://github.com/ilyaz-ai/Proc-Spawner-results/blob/f6b8610876525ef743f52e2fc9c1054e0e8be1ca/upstream-reports-bash.md>.  Since then:

- 2026-12-01, case 2 (`shift 3` does not end the shell) corrected.  It quoted POSIX.1-2017 2.8.1 ("Special built-in
  utility error: shall exit") as the rule bash breaks; but the page of `shift` is more specific and lets a
  non-interactive shell go on, with a non-zero exit status and a warning, which is what bash does (status 1).  So
  the case is now only that bash contradicts its own manual ("Bash POSIX Mode", item 24), and its "Intended?" is 60%
  instead of 15%.
- 2026-12-01, case 6 added (`${v%word}` with `v` empty does not expand `word`): found in the corpus runs of
  2026-12-01, after the report was sent; not reported yet.
- 2026-12-04, case 7 added (an `IFS` character of more than one byte next to a blank is taken apart).  It was found
  on 2026-12-04, with test strings rather than corpus snippets, and run that day with Ubuntu's bash 5.2.21 and with
  bash 5.3.20 and 5.4-devel built again from the commits named at the top; not reported yet.  (A third case under
  "Fixed in bash 5.3", added the same day, was taken out again that day: what is added now is only what the
  development version still has.)
- 2026-12-04, later that day, case 7: what it said of dash was true of Ubuntu's dash 0.5.12 only.  dash 0.5.13.6,
  built since, takes a character of more than one byte as one character and does the case right; the table row and
  the section now say so.
- 2026-12-05, the section "Fixed in bash 5.3" removed, with its two entries (the error of `export` ends the shell;
  errors inside a function of a `-c` string are labelled with `$0`: both wrong in bash 5.2.21, right since 5.3).  The
  report now holds only what the development version of bash still has.  The section as it was sent:
  <https://github.com/ilyaz-ai/Proc-Spawner-results/blob/f6b8610876525ef743f52e2fc9c1054e0e8be1ca/upstream-reports-bash.md#fixed-in-bash-53>;
  the last version of this file that had it:
  <https://github.com/ilyaz-ai/Proc-Spawner-results/blob/95a4a7b469464316ed28a68c34fadbce49ed836d/upstream-reports-bash.md#fixed-in-bash-53>.
- 2026-12-05, cases 8 to 13 added: found on 2026-12-04 with the module's tests of what POSIX.1-2024 asks ("Where they
  come from"); not reported yet.

## Sources

- POSIX.1-2017 (The Open Group Base Specifications Issue 7, 2018 edition), read on 2026-11-27 at
  <https://pubs.opengroup.org/onlinepubs/9699919799/>: XCU 2.5.2, 2.8.1, 2.8.2; the utility `sh` (from the Ubuntu
  package manpages-posix 2017a-2).
- POSIX.1-2024 (Issue 8), at <https://pubs.opengroup.org/onlinepubs/9799919799/>, read on 2026-12-01 from a copy of the
  page: XCU 2.6.2, `shift`.
- For case 7, XCU 2.6.5 of both editions, read on 2026-12-04 at the two addresses above; and bash's source, the file
  `subst.c` of the commits `9c46586` (5.3.20) and `edeabcf` (`devel`) of <https://git.savannah.gnu.org/git/bash.git>.
- For cases 8 to 13: POSIX.1-2024, read on 2026-12-04 at the address above: XCU 2.8.1, 2.9.1.4, 2.9.3.1, 2.15
  (`break`, `dot`), the utilities `getopts`, `jobs`, `test`, `wait`; XBD 8.3.  POSIX.1-2017, read the same day, where a
  case says "in both editions".
- bash's manual page and info manual ("Bash POSIX Mode"), from the Ubuntu package bash 5.2.21-2ubuntu4.
