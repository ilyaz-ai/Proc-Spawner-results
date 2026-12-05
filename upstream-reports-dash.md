# Possible bugs of dash 0.5.13

Twenty-five places where dash seems to contradict POSIX, its own manual, or itself, and a section on what POSIX.1-2024
added.  All are in the latest release, dash 0.5.13.6 (the tag `v0.5.13.6`, which is also the head of the branch
`master`, commit `0a896bf` of 2026-11-11).  Cases 1 to 21 are also in Ubuntu's dash 0.5.12 (package 0.5.12-6ubuntu5,
Ubuntu 24.04), with which the first twelve were found; cases 22 to 25 are new in 0.5.13.  The bash report is
[`upstream-reports-bash.md`](upstream-reports-bash.md).

**This file has changed since it was sent to the mailing list** (the version sent, of 2026-11-27:
<https://github.com/ilyaz-ai/Proc-Spawner-results/blob/f6b8610876525ef743f52e2fc9c1054e0e8be1ca/upstream-reports-dash.md>): a count in case 2 corrected, cases 12 to 25 and the section "New in POSIX.1-2024, not in dash" added, the section "Fixed in dash 0.5.13" removed.  What changed, and why:
["Changes since it was sent"](#changes-since-it-was-sent), at the end.

**Configuration**: dash 0.5.13.6 built on the machine of the runs from <https://git.kernel.org/pub/scm/utils/dash/dash.git>,
tag `v0.5.13.6`, with `./autogen.sh && ./configure` (CFLAGS `-g -O2`) and gcc 13.3.0 (Ubuntu
13.3.0-6ubuntu2~24.04.1); Ubuntu 24.04 in a container, x86_64; `uname -a`: `Linux vm 6.18.44-fc-v880 #1 SMP PREEMPT_DYNAMIC @0 x86_64 x86_64 x86_64 GNU/Linux`.

**Where they come from.**  The Perl module Proc::ShellSpawn, of the CPAN distribution Proc-Spawner
(<https://metacpan.org/dist/Proc-Spawner>), runs shell text itself.  To test it, 41,952 snippets of shell text, taken
from public collections, were run in dash (`dash -c TEXT`), in bash 5.2.21 (`bash --posix -c TEXT`) and in the module,
each in a fresh directory, as an unprivileged user, for at most 5 seconds, and the results compared.  The runs are in
this repository, <https://github.com/ilyaz-ai/Proc-Spawner-results>.  Every place where dash and bash differed was read,
and the cases below are the ones a dialect difference does not explain.  A snippet's ID names its collection (`TL:` the
tldr pages, `NB:` NL2Bash, `SC:` ShellCheck's test cases, `PB:` the pure bash bible) and where in it the snippet is (a
file and line, an item's number, or a test's name); its text is in
the file `samples.jsonl` of the collections
[`proc-spawner/2026-11-22-post-0.13/`](https://github.com/ilyaz-ai/Proc-Spawner-results/tree/main/proc-spawner/2026-11-22-post-0.13)
and
[`proc-spawner/2026-11-26-post-0.13-rejected/`](https://github.com/ilyaz-ai/Proc-Spawner-results/tree/main/proc-spawner/2026-11-26-post-0.13-rejected).
Cases 13 to 25 and the last section came another way.  The module has tests of its own for what POSIX.1-2024 asks: 242
strings of shell text, each with the result the standard gives.  On 2026-12-04 these were run through dash 0.5.12,
dash 0.5.13.6 and bash, every string in which a shell differed was read, and for each kind of difference that the
standard's text decides a short command was written for this report.  These cases have no snippets.

**Checked.**  Each command below was run on 2026-11-27, in an empty directory, with dash 0.5.13.6 and bash 5.3.20 (the
latest releases, built from source), and printed what is shown (`$` starts a command; `[status N]` is the exit status
of that whole command line).  Ubuntu's dash 0.5.12 printed the same, apart from `alias a` in section 3 (`a='b'` instead of `'a=b'`); Ubuntu's bash 5.2.21 apart from the wording of its usage line in section 6.  The rules are quoted from the texts listed under "Sources".
Cases 13 to 25 and the last section were run on 2026-12-05 instead, the same way, with dash 0.5.13.6 and bash 5.3.20
built again from the same sources.  Ubuntu's dash 0.5.12 printed the same in cases 13 to 21; cases 22 to 25 it does
right, as each says.  Ubuntu's bash 5.2.21 and bash 5.4-devel printed the same as bash 5.3.20, apart from cases 17 and
20, which say how.

**Intended?** is an estimate of the probability that the behaviour is deliberate, or allowed by the standard: a
judgement from the wording of the standard and of the manual, and from whether dash behaves the same way elsewhere.  It
is not a measurement.

How to use the table: copy a row's command as one line and run it in bash, in a new empty directory (rows 9, 10, 17, 18 and 21 write files or directories there; row 9 needs `strace`).  The column "dash prints" is what that command printed on
2026-11-27 with dash 0.5.13.6 and bash 5.3.20 found first on `PATH` (their directory before `/usr/bin`; rows 13 to 25: on 2026-12-05); the column "bash prints" is what the same command
printed with every `dash` replaced by `bash --posix` (bash in its POSIX mode; plain `bash` differs in rows 5
and 6).  The output columns show standard output and standard error together (as with `2>&1`), one output line per line.  Each `echo $?` prints the exit status of the command just before it; `DIR` stands for the absolute path of the directory the command ran in.  `PID` stands for a process ID.  In the Markdown source of the table, `\|` stands for `|`.  The number of each row links to a section
with more detail and the rules quoted in full.

| # | Run this, in an empty directory | dash prints | bash prints | Why it looks wrong | Snippets | Intended? |
|---|---|---|---|---|---|---|
| [1](#1-a-quote-right-after--is-not-a-quote) | `dash -c 'false && echo ${x"y"}; echo ok'; echo $?` | <code>dash: 1: Syntax error: Unterminated quoted string</code><br><code>2</code> | <code>ok</code><br><code>0</code> | The `${…}` is never run, yet the whole script fails to parse. POSIX 2.3 rule 5, 2.6.2: quotes inside `${…}` are skipped over | `SC:Analytics.hs:prop_checkBadParameterSubstitution6`, `SC:Analytics.hs:prop_checkBadParameterSubstitution10` | 15% |
| [2](#2-with-home-empty--gives-no-field) | `dash -c 'HOME=; set -- ~; echo $#'; echo $?` | <code>0</code><br><code>0</code> | <code>1</code><br><code>0</code> | POSIX.1-2024 2.6.1: `~` with `HOME` empty gives one empty field | 66 in all, among them `NB:10096`, `NB:10108`, `NB:10109` | 20% |
| [3](#3-alias-does-not-discard---) | `dash -c 'alias -- a=b'; echo $?` | <code>alias: -- not found</code><br><code>1</code> | <code>0</code> | POSIX 1.4: a utility that takes no options must discard a first `--`; `alias` takes none (in 0.5.12 `type --` failed the same way) | `NB:8077`, `SC:Checks/ShellSupport.hs:prop_checkBashisms124` (both `type`) | 20% |
| [4](#4-cd-nosuch-succeeds) | `cd /tmp; dash -c 'cd nosuch/.. && pwd'; echo $?` | <code>/tmp</code><br><code>0</code> | <code>bash: line 1: cd: nosuch/..: No such file or directory</code><br><code>1</code> | POSIX `cd` step 8.b.i: if `nosuch` is not a directory, an error and nothing more | `SC:Analytics.hs:prop_checkUncheckedPopd13` | 30% |
| [5](#5-kill--l-lists-0-and-kill--l-0-refuses-it) | `dash -c 'kill -l \| head -n 2 \| cut -c 1-20; kill -l 0'; echo $?` | <code>0</code><br><code>HUP</code><br><code>dash: 1: kill: invalid signal number or exit status: 0</code><br><code>2</code> | <code>HUP INT QUIT ILL TRA</code><br><code>EXIT</code><br><code>0</code> | `0` is not a signal name, and dash refuses to name it. POSIX `kill -l`; dash's manual | `TL:common/kill.md:13`, `TL:linux/kill.md:13` | 35% |
| [6](#6--without-an-operand-succeeds) | `dash -c '.; echo after'; echo $?` | <code>after</code><br><code>0</code> | <code>bash: line 1: .: filename argument required</code><br><code>.: usage: . [-p path] filename [arguments]</code><br><code>2</code> | POSIX `dot`: the file operand is required; 2.8.1: a special built-in's error ends a non-interactive shell | `TL:common/regex.md:10` | 40% |
| [7](#7-traps-message-lacks-the-shells-prefix) | `dash -c 'trap f SIGKILL; local'; echo $?` | <code>trap: SIGKILL: bad trap</code><br><code>dash: 1: local: not in a function</code><br><code>2</code> | <code>bash: line 1: local: can only be used in a function</code><br><code>1</code> | Only `trap`'s message lacks the `dash: 1:` prefix | `SC:Checks/Commands.hs:prop_checkNonportableSignals4`, `SC:Checks/Commands.hs:prop_checkTrapQuotes3` | 70% |
| [8](#8----a-file--is-an-error) | `dash -c '[ ! -a file ]; echo $?; [ ! = x ]; echo $?'` | <code>dash: 1: [: -a: unexpected operator</code><br><code>2</code><br><code>1</code> | <code>0</code><br><code>1</code> | POSIX.1-2017 `test`, 3 arguments: a binary primary in the middle wins (`-a` is one there; POSIX.1-2024 removed it) | `SC:Checks/ShellSupport.hs:prop_checkNegatedUnaryOps5`, `SC:Analytics.hs:prop_checkUnaryTestA2` | 75% |
| [9](#9-a-message-is-written-in-three-pieces) | `strace -e trace=write -o t dash -c nosuchA 2>/dev/null; grep -c '^write(2' t` | <code>3</code> | <code>1</code> | One message, three writes (prefix, text, newline), so two commands of a pipeline that fail together can mix their messages; the section shows it. No rule; output quality | `TL:linux/gcrane-completion.md:21`, `TL:linux/abbr.md:21` | 75% |
| [10](#10-a-non-executable-file-on-path-permission-denied-with-status-127) | `mkdir -p p; echo 'echo hi' > p/foo; chmod 644 p/foo; dash -c 'PATH=$PWD/p; foo'; echo $?` | <code>dash: 1: foo: Permission denied</code><br><code>127</code> | <code>bash: line 1: DIR/p/foo: Permission denied</code><br><code>126</code> | 127 is right (XBD 8.3: PATH finds only executable files); the message is that of 126 | `PB:README.md:1630`, `PB:README.md:1636`, `PB:README.md:1672`, `PB:README.md:1682` | 80% |
| [11](#11-type-writes-not-found-to-standard-output) | `dash -c 'type nosuchcmd' 2>/dev/null; echo $?` | <code>nosuchcmd: not found</code><br><code>127</code> | <code>1</code> | Allowed: POSIX `type` leaves the output's form open, and dash's manual lists "not found" as a result | `NB:5652` | 90% |
| [12](#12-vword-with-v-unset-does-not-expand-word) | `dash -c 'unset v y; : "${v%${y=1}}"; echo "y=${y-unset}"; v=; : "${v%${y=1}}"; echo "y=${y-unset}"'; echo $?` | <code>y=unset</code><br><code>y=1</code><br><code>0</code> | <code>y=unset</code><br><code>y=unset</code><br><code>0</code> | POSIX.1-2024 2.6.2: in `%`, `%%`, `#` and `##` "the word shall be expanded to produce a pattern", whatever the parameter's state; dash skips it when `v` is unset (row 12 was added on 2026-12-01) | `SC:Analytics.hs:prop_checkUnquotedParameterExpansionPattern2` | 35% |
| [13](#13-set--u-does-not-cover-a-variable-in-arithmetic) | `dash -c 'set -u; echo $((x + 1)); echo after'; echo $?` | <code>1</code><br><code>after</code><br><code>0</code> | <code>bash: line 1: x: unbound variable</code><br><code>127</code> | POSIX.1-2024 `set -u`: an unset parameter is an error "in a parameter expansion or an arithmetic expansion"; dash takes the bare `x` as 0 (row 13 was added on 2026-12-05) | none: a test of the module | 35% |
| [14](#14-an-expansion-error-inside-a-here-document-does-not-end-the-shell) | `dash -c "$(printf 'set -u\ncat <<E\n$x\nE\necho after\n')"; echo $?` | <code>dash: 2: x: parameter not set</code><br><code>after</code><br><code>0</code> | <code>bash: line 2: x: unbound variable</code><br><code>after</code><br><code>0</code> | POSIX 2.8.1: an expansion error ends a non-interactive shell; outside a here-document the same error ends dash (but see the section: the table's rows for redirection errors) (row 14 was added on 2026-12-05) | none: a test of the module | 50% |
| [15](#15-dash-nosuchfile-ends-with-status-2) | `dash nosuchfile; echo $?` | <code>dash: 0: cannot open nosuchfile: No such file</code><br><code>2</code> | <code>bash: nosuchfile: No such file or directory</code><br><code>127</code> | POSIX `sh`, EXIT STATUS: "127 A specified command_file could not be found by a non-interactive shell." (row 15 was added on 2026-12-05) | none: a test of the module | 20% |
| [16](#16-wait-for-the-same-process-a-second-time-gives-its-status-again) | `dash -c '(exit 3) & a=$!; wait $a; echo st=$?; wait $a; echo st=$?'; echo $?` | <code>st=3</code><br><code>st=3</code><br><code>0</code> | <code>st=3</code><br><code>bash: line 1: wait: pid PID is not a child of this shell</code><br><code>st=127</code><br><code>0</code> | POSIX.1-2024 `wait`: a process ID that was waited for "shall be removed from the list" of known ones, and an unknown one gives 127 (row 16 was added on 2026-12-05) | none: a test of the module | 45% |
| [17](#17-command--v-prog-writes-the-name-as-given) | `printf 'echo hi\n' > prog; chmod +x prog; dash -c 'command -v ./prog'; echo $?` | <code>./prog</code><br><code>0</code> | <code>./prog</code><br><code>0</code> | POSIX.1-2024 `command -v`: "command_names including a <slash> character ... shall be written as absolute pathnames" (row 17 was added on 2026-12-05) | none: a test of the module | 30% |
| [18](#18--given-a-directory-succeeds-without-a-message) | `mkdir d; dash -c '. ./d; echo "after $?"'; echo $?` | <code>after 0</code><br><code>0</code> | <code>bash: line 1: .: ./d: is a directory</code><br><code>after 1</code><br><code>0</code> | A directory has no commands to read, and `.` reports success; for a missing file dash ends with status 2. POSIX 2.8.1: a special built-in's error ends a non-interactive shell (row 18 was added on 2026-12-05) | none: a test of the module | 40% |
| [19](#19-break-2-in-a-subshell-with-one-loop-of-its-own-ends-the-subshell) | `dash -c 'for i in 1; do (for j in 2; do break 2; done; echo x); echo y; done'; echo $?` | <code>y</code><br><code>0</code> | <code>x</code><br><code>y</code><br><code>0</code> | POSIX `break`: the loop outside the subshell does not enclose the `break`, so `break 2` exits the one loop inside, and `echo x` runs (row 19 was added on 2026-12-05) | none: a test of the module | 25% |
| [20](#20-test--t-abc-is-an-error) | `dash -c 'test -t abc; echo "st=$?"'; echo $?` | <code>dash: 1: test: Illegal number: abc</code><br><code>st=2</code><br><code>0</code> | <code>bash: line 1: test: abc: integer expected</code><br><code>st=2</code><br><code>0</code> | POSIX `test -t`: "False if file_descriptor is not a valid file descriptor number": status 1 and no message (row 20 was added on 2026-12-05) | none: a test of the module | 40% |
| [21](#21-pwd-in-a-removed-directory-reports-success) | `dash -c 'mkdir -p a/b; cd a/b; rmdir ../b ../../a; pwd -P; echo "st=$?"; pwd; echo "st=$?"'; echo $?` | <code>dash: 1: pwd: getcwd() failed: No such file or directory</code><br>(an empty line)<br><code>st=0</code><br><code>DIR/a/b</code><br><code>st=0</code><br><code>0</code> | <code>pwd: error retrieving current directory: getcwd: cannot access parent directories: No such file or directory</code><br><code>st=1</code><br><code>pwd: error retrieving current directory: getcwd: cannot access parent directories: No such file or directory</code><br><code>pwd: error retrieving current directory: getcwd: cannot access parent directories: No such file or directory</code><br><code>st=1</code><br><code>0</code> | POSIX `pwd`: without a pathname of the current directory both forms fail (">0 An error occurred"); dash returns 0 twice, once with an empty line and once with the old name (row 21 was added on 2026-12-05) | none: a test of the module | 30% |
| [22](#22-two--in-one-word-give-one-empty-field-when-there-are-no-parameters) | `dash -c 'set --; set -- "$@""$@"; echo $#'; echo $?` | <code>1</code><br><code>0</code> | <code>0</code><br><code>0</code> | POSIX 2.5.2: without positional parameters `"$@"` gives zero fields; an empty field is left only by another part of the word that is a quoted null string, and there is none. New in 0.5.13 (row 22 was added on 2026-12-05) | none: a test of the module | 15% |
| [23](#23-after-optind1-getopts-does-not-start-over) | `dash -c 'getopts ab o -a; echo "st=$? o=$o"; OPTIND=1; getopts ab o -b; echo "st=$? o=$o"'; echo $?` | <code>st=0 o=a</code><br><code>st=1 o=?</code><br><code>0</code> | <code>st=0 o=a</code><br><code>st=0 o=b</code><br><code>0</code> | POSIX `getopts`: "If the application sets OPTIND to the value 1, a new set of parameters can be used"; dash reports the end of options. New in 0.5.13 (row 23 was added on 2026-12-05) | none: a test of the module | 10% |
| [24](#24-in-the-c-locale-a-byte-above-127-in-ifs-does-not-split) | `LC_ALL=C dash -c 'IFS=$(printf "\351"); y=$(printf "a\351b"); set -- $y; echo $#'; echo $?` | <code>1</code><br><code>0</code> | <code>2</code><br><code>0</code> | POSIX 2.6.5: each character of `IFS` is a delimiter, and in the POSIX locale each byte is a character; `:` in place of the byte splits. New in 0.5.13 (row 24 was added on 2026-12-05) | none: a test of the module | 10% |
| [25](#25-alias-writes-the-name-and-the-value-in-one-pair-of-quotes) | `dash -c 'alias a=b; alias a'; echo $?` | <code>'a=b'</code><br><code>0</code> | <code>a='b'</code><br><code>0</code> | POSIX `alias`: the format is "%s=%s\n", name, value, with the value quoted for reinput; dash 0.5.12 and bash write `a='b'`. New in 0.5.13 (row 25 was added on 2026-12-05) | none: a test of the module | 60% |

## 1. A quote right after `${` is not a quote

```
$ dash -c 'false && echo ${x"y"}; echo ok'
dash: 1: Syntax error: Unterminated quoted string
[status 2]
$ dash -c "if false; then echo \${'x'}; fi; echo ok"
dash: 1: Syntax error: Unterminated quoted string
[status 2]
$ bash --posix -c 'false && echo ${x"y"}; echo ok'
ok
[status 0]
```

The first `"` (or `'`) after `${x` is not taken as opening a quoted string; the next one then opens a string that
runs to the end of the text.  So the whole text fails to parse, although the invalid expansion is never reached.

POSIX.1-2017, 2.3 Token Recognition, rule 5: "if instances of expansions or quoting are found nested within the
substitution, the shell shall recursively process them in the manner specified for the construct that is found."
2.6.2 Parameter Expansion: "The matching closing brace shall be determined by counting brace levels, skipping over
enclosed quoted strings, and command substitutions."

Snippets: `SC:Analytics.hs:prop_checkBadParameterSubstitution6` (`${"bar"}`),
`SC:Analytics.hs:prop_checkBadParameterSubstitution10` (`${'foo'}`).  Intended: 15%.

## 2. With `HOME` empty, `~` gives no field

```
$ dash -c 'HOME=; set -- ~; echo $#'
0
[status 0]
$ bash --posix -c 'HOME=; set -- ~; echo $#'
1
[status 0]
```

POSIX.1-2024, 2.6.1 Tilde Expansion: "If the word being expanded consists of only the <tilde> character and HOME is
set to the null string, this produces an empty field (as opposed to zero fields) as the expanded word."  POSIX.1-2017
says less, but points the same way: "The pathname resulting from tilde expansion shall be treated as if quoted to
prevent it being altered by field splitting and pathname expansion" (a quoted empty string is an empty field).

Snippets: 66, each run, among other environments, in one that sets `HOME` empty, where dash's result differed for
this reason: d<details><summary>the 66 IDs</summary>

`NB:10096`, `NB:10108`, `NB:10109`, `NB:10450`, `NB:10451`, `NB:10452`, `NB:10454`, `NB:10544`, `NB:10835`, `NB:10836`, `NB:10893`, `NB:11229`, `NB:11230`, `NB:11292`, `NB:11294`, `NB:11296`, `NB:11356`, `NB:11513`, `NB:11522`, `NB:11574`, `NB:1166`, `NB:12317`, `NB:12318`, `NB:1352`, `NB:1371`, `NB:2263`, `NB:2422`, `NB:2672`, `NB:2761`, `NB:2831`, `NB:2832`, `NB:2833`, `NB:2835`, `NB:2836`, `NB:2837`, `NB:2881`, `NB:3147`, `NB:3152`, `NB:3235`, `NB:3278`, `NB:3295`, `NB:3296`, `NB:348`, `NB:3548`, `NB:3558`, `NB:3586`, `NB:3814`, `NB:3952`, `NB:4130`, `NB:5075`, `NB:5076`, `NB:5077`, `NB:5103`, `NB:52`, `NB:5398`, `NB:6297`, `NB:6578`, `NB:6608`, `NB:8172`, `NB:8955`, `NB:8960`, `NB:8964`, `NB:8965`, `NB:8966`, `NB:8998`, `TL:common/~.md:8`

</details>mmon/gh-copilot.md:25`, `TL:common/kubectl-completion.md:16`, `TL:common/kubectl-completion.md:28`, `TL:common/nix.md:11`, `TL:common/npm-completion.md:12`, `TL:common/npm-completion.md:16`, `TL:common/ssh-keyscan.md:20`, `TL:common/starship-init.md:12`, `TL:common/starship-init.md:16`, `TL:common/~.md:8`, `TL:linux/conky.md:12`, `TL:linux/gcrane-completion.md:33`

</details>

Intended: 20%.

## 3. `alias` does not discard `--`

```
$ dash -c 'alias -- a=b; echo "st=$?"; alias a'
alias: -- not found
st=1
'a=b'
[status 0]
$ dash -c 'command -V -- ls; echo "st=$?"'
ls is /usr/bin/ls
st=0
[status 0]
```

`alias` complains about the `--` but sets the alias.  dash's `command`, `umask`, `cd`, `read` and, since 0.5.13,
`type` do discard a first `--`.

POSIX.1-2017, 1.4 Utility Description Defaults, OPTIONS: "Standard utilities that do not accept options, but that do
accept operands, shall recognize "--" as a first argument to be discarded."  The OPTIONS of `alias`: "None."  (2.14
lifts the rule only for some special built-ins; `alias` is not a special built-in.)

Snippets: `NB:8077` (`SCRIPT=$( readlink -m $( type -p $0 ))`), `SC:Checks/ShellSupport.hs:prop_checkBashisms124`
(`type -p test`).  Both pass `-p` to `type`, which need not accept it; trying them showed the `--` case, first with
`type`, then with `alias`.  Intended: 20%.

## 4. `cd nosuch/..` succeeds

```
$ dash -c 'cd /tmp && cd nosuch/.. && pwd'
/tmp
[status 0]
$ bash --posix -c 'cd /tmp && cd nosuch/.. && pwd'
bash: line 1: cd: nosuch/..: No such file or directory
[status 1]
```

(`/tmp` has no `nosuch`.)  POSIX.1-2017, `cd`, DESCRIPTION, step 8.b (the default, logical handling of `..`): "For each
dot-dot component, if there is a preceding component and it is neither root nor dot-dot, then: i. If the preceding
component does not refer (in the context of pathname resolution with symbolic links followed) to a directory, then the
cd utility shall display an appropriate error message and no further steps shall be taken."

Snippet: `SC:Analytics.hs:prop_checkUncheckedPopd13` (`cd ../../.../..`, where `...` does not exist).  Intended: 30%.

## 5. `kill -l` lists `0`, and `kill -l 0` refuses it

```
$ dash -c 'kill -l | head -3'
0
HUP
INT
[status 0]
$ dash -c 'kill -l 0'
dash: 1: kill: invalid signal number or exit status: 0
[status 2]
```

`0` is not a signal name, and dash itself refuses to name a signal 0.  POSIX.1-2017, `kill`, `-l`: "Write all values
of signal_name supported by the implementation, if no operand is given."  dash's manual: "List available signal names
without the SIG prefix (sigspecs).  If signum specified, display just the sigspec for that signal."

Snippets: `TL:common/kill.md:13`, `TL:linux/kill.md:13` (`kill -l`).  Intended: 35%.

## 6. `.` without an operand succeeds

```
$ dash -c '.; echo "after, st=$?"'
after, st=0
[status 0]
$ bash --posix -c '.; echo after'
bash: line 1: .: filename argument required
.: usage: . [-p path] filename [arguments]
[status 2]
```

POSIX.1-2017, `dot`, SYNOPSIS: `. file` (the operand is required; a missing one is a usage error).  2.8.1
Consequences of Shell Errors, for a non-interactive shell: "Special built-in utility error: shall exit", with a
diagnostic message.

Snippet: `TL:common/regex.md:10` (`.`).  Intended: 40%.

## 7. `trap`'s message lacks the shell's prefix

```
$ dash -c 'trap f SIGKILL; echo "st=$?"; local'
trap: SIGKILL: bad trap
st=1
dash: 1: local: not in a function
[status 2]
```

The other messages start with the shell's name and the line number (`dash: 1:`); this one does not.  The status 1
and going on after it are right.  No rule; only inconsistent with the rest of dash.

Snippets: `SC:Checks/Commands.hs:prop_checkNonportableSignals4` (`trap f SIGKILL`),
`SC:Checks/Commands.hs:prop_checkTrapQuotes3`.  Intended: 70%.

## 8. `[ ! -a file ]` is an error

```
$ dash -c '[ ! -a file ]; echo "st=$?"; [ ! = x ]; echo "st=$?"'
dash: 1: [: -a: unexpected operator
st=2
st=1
[status 0]
$ bash --posix -c '[ ! -a file ]; echo "st=$?"'
st=0
[status 0]
```

POSIX.1-2017, `test`, 3 arguments: "If $2 is a binary primary, perform the binary test of $1 and $3."  dash does so for
`[ ! = x ]` (the strings `!` and `x` differ: 1), but not for `-a` (and `-o`), which are binary primaries there (XSI,
marked obsolescent); bash gives 0 (`!` and `file` are both non-empty).  POSIX.1-2024, `test`: "The -a and -o binary
primaries and the '(' and ')' operators have been removed", so by 2024 the result is unspecified.

Snippets: `SC:Checks/ShellSupport.hs:prop_checkNegatedUnaryOps5`, `SC:Analytics.hs:prop_checkUnaryTestA2`.
Intended: 75%.

## 9. A message is written in three pieces

```
$ strace -e trace=write -o trace.txt dash -c nosuchcmd1 2>/dev/null; grep '^write' trace.txt
write(2, "dash: 1: ", 9)                = 9
write(2, "nosuchcmd1: not found", 21)   = 21
write(2, "\n", 1)                       = 1
```

So when two commands of a pipeline fail at the same moment, their messages can mix.  The run of the snippet `gcrane
completion fish | source` recorded this standard error:

```
/usr/bin/dash: 1: /usr/bin/dash: 1: gcrane: not foundsource: not found
```

followed by two newlines.  It depends on timing, and is easy to see.  In 60 tries of

```
$ dash -c 'nosuchA | nosuchB'
```

the two messages came out mixed in some runs and not in others, depending on timing and on where the output goes:
between 0 and 6 times in a series of 60 with the output captured by `$(…)`, 23 times in 600 with it written to a
file.  For example

```
dash: 1: dash: 1: nosuchA: not found
nosuchB: not found
```

(the message of `nosuchB` can also come first); the other times they came out as two whole lines.  No rule;
output quality.

Snippets: `TL:linux/gcrane-completion.md:21`, `TL:linux/abbr.md:21`.  Intended: 75%.

## 10. A non-executable file on `PATH`: "Permission denied" with status 127

```
$ mkdir p && printf 'echo hi\n' > p/foo && chmod 644 p/foo
$ dash -c 'PATH=$PWD/p; foo; echo "st=$?"; $PWD/p/foo; echo "st=$?"'
dash: 1: foo: Permission denied
st=127
dash: 1: DIR/p/foo: Permission denied
st=126
[status 0]
$ dash -c '""; echo "st=$?"'
dash: 1: : Permission denied
st=127
[status 0]
```

(`DIR` stands for the current directory.)  127 is right: XBD 8.3, PATH, is searched "until an executable file
with the specified name and appropriate execution permissions is found", and POSIX.1-2017 2.9.1.1: "If the search is
unsuccessful, the command shall fail with an exit status of 127".  But the message says "Permission denied", as for a
file found and not executable (126).  bash says 126 for the first two commands; for the empty command name `""` it
says ": command not found", status 127.

Snippets: `PB:README.md:1630` (`"$BASH"`, empty in dash), `PB:README.md:1636`, `PB:README.md:1672`,
`PB:README.md:1682`.  Intended: 80%.

## 11. `type` writes "not found" to standard output

```
$ dash -c 'type nosuchcmd 2>/dev/null; echo "st=$?"'
nosuchcmd: not found
st=127
[status 0]
```

bash writes it to standard error.  Allowed: POSIX.1-2017, `type`, STDOUT: "The standard output of type contains
information about each operand in an unspecified format."  dash's manual: "Possible resolutions are: shell keyword,
alias, shell builtin, command, tracked alias and not found."  Listed because a script that captures `$(type -p x)`
gets the text: `NB:5652` (`file $(readlink -f $(type -p rename))`).  Intended: 90%.

## 12. `${v%word}` with `v` unset does not expand `word`

```
$ dash -c 'unset v; : "${v%$(echo ran >&2)}"; echo after'
after
$ dash -c 'v=; : "${v%$(echo ran >&2)}"; echo after'
ran
after
$ dash -c 'unset v y; : "${v##${y=1}}"; echo "y=${y-unset}"'
y=unset
```

The same with `%%`, `#` and `##`: when `v` is unset, dash does not expand the word, so its command substitutions and
assignments do not happen; when `v` is set, also to the empty string, it does.  bash skips the word when `v` is unset
or empty ([its report](upstream-reports-bash.md), section 6).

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
where the program `x` got a stand-in that logs its calls.  Intended: 35% (a shortcut: with the parameter unset there
is nothing to remove).

## 13. `set -u` does not cover a variable in arithmetic

```
$ dash -c 'set -u; echo $((x + 1)); echo after'
1
after
[status 0]
$ dash -c 'set -u; echo $(($x + 1)); echo after'
dash: 1: x: parameter not set
[status 2]
```

After `set -u` the use of a variable that is not set is an error.  dash applies this to `$x`, also inside `$(( ))`
(the second command), but not to the bare name `x` there: it takes it as 0 and goes on.  bash writes `x: unbound
variable` and ends in both forms.

POSIX.1-2024, `set`, `-u`: "When the shell tries to expand, in a parameter expansion or an arithmetic expansion, an
unset parameter other than the '@' and '*' special parameters, it shall write a message to standard error and the
expansion shall fail with the consequences specified in 2.8.1 Consequences of Shell Errors."  POSIX.1-2017 has the
sentence without the words "in a parameter expansion or an arithmetic expansion".

Snippets: none (the command comes from the module's own tests; see "Where they come from").  Intended: 35%.

## 14. An expansion error inside a here-document does not end the shell

```
$ dash -c 'set -u; cat <<E
$x
E
echo after'
dash: 1: x: parameter not set
after
[status 0]
$ dash -c 'cat <<E
${x:?boom}
E
echo after'
dash: 1: x: boom
after
[status 0]
$ dash -c 'set -u; echo $x; echo after'
dash: 1: x: parameter not set
[status 2]
```

The shell expands `$x` in the text of a here-document.  Here `x` is not set: under `set -u`, or with `${x:?boom}`,
that is an error.  dash writes the message and goes on to `echo after`; the same error outside a here-document (the
third command) ends it with status 2.  bash goes on as dash does when the command is a program, as `cat` here, and
ends when it is a built-in ([the bash report](upstream-reports-bash.md), case 8).

POSIX 2.8.1 Consequences of Shell Errors, the table, in both editions: "Expansion error": a non-interactive shell
"shall exit".  A second reading is possible.  A here-document is a redirection, and the same table says, for a
"Redirection error with other utilities (not special built-ins)", "shall not exit".  If a failed expansion inside a
here-document counts as a redirection error, dash is right.

Snippets: none (the command comes from the module's own tests; see "Where they come from").  Intended: 50%.

## 15. `dash nosuchfile` ends with status 2

```
$ dash nosuchfile
dash: 0: cannot open nosuchfile: No such file
[status 2]
```

dash is given the name of a script file that does not exist.  bash ends with 127 (`bash --posix nosuchfile`).

POSIX `sh`, EXIT STATUS, in both editions: "127 A specified command_file could not be found by a non-interactive
shell."

Snippets: none (the command comes from the module's own tests; see "Where they come from").  Intended: 20%.

## 16. `wait` for the same process a second time gives its status again

```
$ dash -c '(exit 3) & a=$!; wait $a; echo st=$?; wait $a; echo st=$?'
st=3
st=3
[status 0]
```

A background command ends with status 3, and the script waits for its process ID twice.  The second `wait` should not
know the process any more and give 127; dash gives 3 again.  bash prints `st=3`, then a message and `st=127`.

POSIX.1-2024, `wait`: "Once a process ID that is known in the current shell execution environment (see 2.13 Shell
Execution Environment) has been successfully waited for, it shall be removed from the list of process IDs that are
known in the current shell execution environment."  And: "If one or more pid operands are specified that represent
unknown process IDs, wait shall treat them as if they were known process IDs that exited with exit status 127."
POSIX.1-2017 has the second sentence and not the first.

Snippets: none (the command comes from the module's own tests; see "Where they come from").  Intended: 45%.

## 17. `command -v ./prog` writes the name as given

```
$ printf 'echo hi\n' > prog; chmod +x prog
[status 0]
$ dash -c 'command -v ./prog'
./prog
[status 0]
```

`prog` is an executable file in the current directory, and `command -v` should write how the shell would run it.  bash
5.3.20 writes `./prog` too; bash 5.4-devel writes the absolute pathname.

POSIX.1-2024, `command`, `-v`: "Executable utilities, regular built-in utilities, command_names including a <slash>
character, and any implementation-provided functions that are found using the PATH variable (as described in 2.9.1.4
Command Search and Execution), shall be written as absolute pathnames."  A name with a slash is never looked up in
`PATH`, so the words "that are found using the PATH variable" cannot limit that part of the list.

Snippets: none (the command comes from the module's own tests; see "Where they come from").  Intended: 30%.

## 18. `.` given a directory succeeds without a message

```
$ mkdir d
[status 0]
$ dash -c '. ./d; echo "after $?"'
after 0
[status 0]
$ dash -c '. ./nope; echo "after $?"'
dash: 1: .: cannot open ./nope: No such file
[status 2]
```

`.` reads commands from a file and runs them.  Given a directory, dash reports success and writes nothing; given a
file that does not exist (the third command), it writes a message and ends.  bash writes `.: ./d: is a directory` and
goes on with status 1 ([the bash report](upstream-reports-bash.md), case 9).

POSIX.1-2024, `dot`: "The shell shall tokenize (see 2.3 Token Recognition) the contents of the file, parse the tokens
(see 2.10 Shell Grammar), and execute the resulting commands in the current environment."  (POSIX.1-2017: "The shell
shall execute commands from the file in the current environment.")  A directory has no contents to read, so `.` cannot
do this: an error of `.`, by this reading; the standard has no sentence about a directory.  Its sentence "If no
readable file is found, a non-interactive shell shall abort" stands in the paragraph about a name without a slash,
which is searched in `PATH`.

Snippets: none (the command comes from the module's own tests; see "Where they come from").  Intended: 40%.

## 19. `break 2` in a subshell with one loop of its own ends the subshell

```
$ dash -c 'for i in 1; do (for j in 2; do break 2; done; echo x); echo y; done'
y
[status 0]
```

An outer loop runs a subshell; inside the subshell there is one loop, and in it `break 2`.  That should leave the
inner loop, and `echo x` should run.  dash skips `echo x`: the subshell ends.  bash prints `x`, then `y`.

POSIX `break`, in both editions: "If n is greater than the number of enclosing loops, the outermost enclosing loop
shall be exited."  A loop encloses a `break` only if the `break` is "Executing in the same execution environment (see
2.13 Shell Execution Environment) as the compound-list of the loop's do-group"; a subshell is another execution
environment.

Snippets: none (the command comes from the module's own tests; see "Where they come from").  Intended: 25%.

## 20. `test -t abc` is an error

```
$ dash -c 'test -t abc; echo "st=$?"'
dash: 1: test: Illegal number: abc
st=2
[status 0]
```

`test -t N` asks whether file descriptor number N is a terminal.  Given what is no number, dash writes a message and
returns 2, the status of an error.  The standard asks for "false": status 1.  bash 5.2.21 returns 1; bash 5.3.20 and
5.4-devel return 2 with a message ([the bash report](upstream-reports-bash.md), case 11).

POSIX `test`, `-t file_descriptor`, in both editions: "True if file descriptor number file_descriptor is open and is
associated with a terminal. False if file_descriptor is not a valid file descriptor number, or if file descriptor
number file_descriptor is not open, or if it is open but is not associated with a terminal."

Snippets: none (the command comes from the module's own tests; see "Where they come from").  Intended: 40%.

## 21. `pwd` in a removed directory reports success

```
$ dash -c 'mkdir -p a/b; cd a/b; rmdir ../b ../../a; pwd -P; echo "st=$?"; pwd; echo "st=$?"'
dash: 1: pwd: getcwd() failed: No such file or directory

st=0
DIR/a/b
st=0
[status 0]
```

The script enters a directory and removes it, then asks for the current directory with `pwd -P` and with plain `pwd`
(`DIR` stands for the directory the command ran in).  `pwd -P` writes a message and an empty line, and returns 0.
Plain `pwd` writes the name the directory had, which no longer exists, and returns 0.  bash writes a message and
returns 1 both times.

POSIX `pwd`, in both editions, `-L` (the default): "If the PWD environment variable contains an absolute pathname of
the current directory and the pathname does not contain any components that are dot or dot-dot, pwd shall write this
pathname to standard output"; "Otherwise, the -L option shall behave as the -P option."  EXIT STATUS: ">0 An error
occurred."

Snippets: none (the command comes from the module's own tests; see "Where they come from").  Intended: 30%.

## 22. Two `"$@"` in one word give one empty field when there are no parameters

```
$ dash -c 'set --; set -- "$@""$@"; echo $#'
1
[status 0]
```

The script removes all positional parameters, sets them from the word `"$@""$@"`, and prints how many there are.  dash
0.5.13.6 prints 1; dash 0.5.12 and bash print 0.  This is new in dash 0.5.13: Ubuntu's dash 0.5.12 does it right (no
release between 0.5.12 and 0.5.13.6 was tried).

POSIX 2.5.2, `@`, in both editions: "If there are no positional parameters, the expansion of '@' shall generate zero
fields, even when '@' is within double-quotes; however, if the expansion is embedded within a word which contains one
or more other parts that expand to a quoted null string, these null string(s) shall still produce an empty field".
Neither part of this word expands to a quoted null string: each is a `"$@"`.

Snippets: none (the command comes from the module's own tests; see "Where they come from").  Intended: 15%.

## 23. After `OPTIND=1`, `getopts` does not start over

```
$ dash -c 'getopts ab o -a; echo "st=$? o=$o"; OPTIND=1; getopts ab o -b; echo "st=$? o=$o"'
st=0 o=a
st=1 o=?
[status 0]
```

The script reads the option `-a`, sets `OPTIND=1`, and reads another command line, `-b`.  The second line should be
`st=0 o=b`: `-b` is in the option list `ab`.  dash 0.5.13.6 returns 1, the status for the end of options, and sets `o`
to `?`.  dash 0.5.12 and bash print `st=0 o=b`.  This is new in dash 0.5.13: Ubuntu's dash 0.5.12 does it right (no
release between 0.5.12 and 0.5.13.6 was tried).

POSIX.1-2024, `getopts`: "If the application sets OPTIND to the value 1, a new set of parameters can be used: either
the current positional parameters or new param values."  (POSIX.1-2017 has the same sentence, with "arg" for "param".)

Snippets: none (the command comes from the module's own tests; see "Where they come from").  Intended: 10%.

## 24. In the C locale a byte above 127 in `IFS` does not split

```
$ LC_ALL=C dash -c 'IFS=$(printf "\351"); y=$(printf "a\351b"); set -- $y; echo $#'
1
[status 0]
$ LC_ALL=C dash -c 'IFS=:; y=a:b; set -- $y; echo $#'
2
[status 0]
```

The script puts the one byte with the octal value 351 into `IFS`, and splits a value that has this byte between `a`
and `b`.  That should give 2 fields; dash 0.5.13.6 does not split.  With `:` (the second command) it splits.  dash
0.5.12 and bash print 2 in both.  This is new in dash 0.5.13: Ubuntu's dash 0.5.12 does it right (no release between
0.5.12 and 0.5.13.6 was tried).

POSIX.1-2017, 2.6.5 Field Splitting: "The shell shall treat each character of the IFS as a delimiter and use the
delimiters as field terminators to split the results of parameter expansion, command substitution, and arithmetic
expansion into fields."  POSIX.1-2024 says the same as an algorithm, whose delimiter is "A byte sequence in the input
which resulted from an expansion and which forms an IFS character that is not IFS white space".  That each byte is a
character in this locale: POSIX.1-2024, XBD 6.2 Character Encoding: "The POSIX locale shall contain 256 single-byte
characters".

Snippets: none (the command comes from the module's own tests; see "Where they come from").  Intended: 10%.

## 25. `alias` writes the name and the value in one pair of quotes

```
$ dash -c 'alias a=b; alias a'
'a=b'
[status 0]
```

dash 0.5.13.6 writes `'a=b'`: the name and the value in one pair of quotes.  dash 0.5.12 and bash write `a='b'`.  This
is new in dash 0.5.13: Ubuntu's dash 0.5.12 does it right (no release between 0.5.12 and 0.5.13.6 was tried).  The new
form can still be given back to `alias` (`alias 'a=b'` defines the same alias), so the change may be deliberate.

POSIX `alias`, STDOUT, in both editions: "The format for displaying aliases (when no operands or only name operands
are specified) shall be: "%s=%s\n", name, value.  The value string shall be written with appropriate quoting so that
it is suitable for reinput to the shell."

Snippets: none (the command comes from the module's own tests; see "Where they come from").  Intended: 60%.

## New in POSIX.1-2024, not in dash

Not counted among the cases above: forms and rules that the 2024 edition of the standard added or changed, and that
dash 0.5.13.6 does not have yet.  They are the ones that the module's tests try; others were not looked for.

```
$ dash -c 'cd -P -e .'
dash: 1: cd: Illegal option -e
[status 2]
$ dash -c 'printf "a:b" | { read -d : v; echo "[$v]"; }'
dash: 1: read: Illegal option -d
[]
[status 0]
$ dash -c 'case a in a) echo 1;& b) echo 2;; esac'
dash: 1: Syntax error: "&" unexpected
[status 2]
$ dash -c 'printf "%2\$s %1\$s\n" a b'
dash: 1: printf: %2$: invalid directive
[status 2]
$ dash -c 'cd ""; echo "st=$?"'
st=0
[status 0]
$ dash -c 'trap "false; (exit); echo sub=\$?; exit" EXIT; (exit 5)'
sub=5
[status 5]
```

The first four are forms that POSIX.1-2024 added: the option `-e` of `cd` (with `-P`: status 1 when the directory was
changed but the new value of `PWD` cannot be determined); the option `-d` of `read` (the line ends at the given
character; the `[]` shows that `v` stayed empty); `;&` in `case` (the commands of the next part run too); numbered
conversions such as `%2$s` in `printf`.  A shell that has them (bash 5.4-devel) prints, in this order: nothing; `[a]`;
`1` and `2`; `b a`.  (bash 5.3.20 has the first three.)  A fifth such form, the quoting `$'...'`, dash 0.5.13 has.

The last two are rules that POSIX.1-2024 changed.  `cd ""`: "If directory is an empty string, cd shall write a
diagnostic message to standard error and exit with non-zero status."; POSIX.1-2017 said "If directory is an empty
string, the results are unspecified."  (bash 5.3.20 writes `cd: null directory` and returns 1.)  And `exit` without a
number: its status is that of the last command, "except that if the exit command would cause the end of execution of a
trap action, the value for the special parameter '?' that is considered "current" shall be the value it had
immediately preceding the trap action"; POSIX.1-2017 said "When exit is executed in a trap action, the last command is
considered to be the command that executed immediately preceding the trap action."  In the last command above the
shell ends with status 5, so the action of `trap ... EXIT` starts with `$?` equal to 5; `false` makes it 1; `(exit)`
runs in a subshell, which it ends, not the action, so by the 2024 rule the subshell's status is 1.  dash gives 5, as
the 2017 sentence had it; bash prints `sub=1`.

## Changes since it was sent

The version sent to the mailing list is that of 2026-11-27:
<https://github.com/ilyaz-ai/Proc-Spawner-results/blob/f6b8610876525ef743f52e2fc9c1054e0e8be1ca/upstream-reports-dash.md>.  Since then:

- 2026-12-01, case 2 (with `HOME` empty, `~` gives no field): the snippets that show it are 66, not 88.  The program
  that counted them took 22 snippets whose difference lies elsewhere (Proc-Spawner's known issue X87, fixed); each of
  the 66 was then read one by one.  The case itself is unchanged.
- 2026-12-01, case 12 added (`${v%word}` with `v` unset does not expand `word`): found in the corpus runs of
  2026-12-01, after the report was sent; not reported yet.
- 2026-12-05, the section "Fixed in dash 0.5.13" removed, with its one entry (`type` discards a first `--`: wrong in
  dash 0.5.12, right since 0.5.13).  The report now holds only what the latest version of dash still has.  The section
  as it was sent:
  <https://github.com/ilyaz-ai/Proc-Spawner-results/blob/f6b8610876525ef743f52e2fc9c1054e0e8be1ca/upstream-reports-dash.md#fixed-in-dash-0513>;
  the last version of this file that had it:
  <https://github.com/ilyaz-ai/Proc-Spawner-results/blob/95a4a7b469464316ed28a68c34fadbce49ed836d/upstream-reports-dash.md#fixed-in-dash-0513>.
- 2026-12-05, cases 13 to 25 and the section "New in POSIX.1-2024, not in dash" added: found on 2026-12-04 with the
  module's tests of what POSIX.1-2024 asks ("Where they come from"); not reported yet.

## Sources

- POSIX.1-2017 (The Open Group Base Specifications Issue 7, 2018 edition), read on 2026-11-27 at
  <https://pubs.opengroup.org/onlinepubs/9699919799/>: XCU 1.4, 2.3, 2.6.1, 2.6.2, 2.8.1, 2.9.1.1, 2.14; XBD 8.3; the
  utilities `cd`, `kill`, `type`, `alias`, `test`, `dot` (from the Ubuntu package manpages-posix 2017a-2).
- POSIX.1-2024 (Issue 8), read the same day at <https://pubs.opengroup.org/onlinepubs/9799919799/>: XCU 2.6.1, `test`;
  XCU 2.6.2 read on 2026-12-01 from a copy of the same page.
- For cases 13 to 25 and the last section: POSIX.1-2024, read on 2026-12-04 at the same address: XCU 2.5.2, 2.6.5,
  2.8.1, 2.9.1.4, 2.15 (`break`, `dot`, `exit`, `set`), the utilities `alias`, `cd`, `command`, `getopts`, `printf`,
  `pwd`, `read`, `sh`, `test`, `wait`; XBD 6.2.  POSIX.1-2017, read the same day, where a case says what that edition
  has.
- dash's manual page, from the Ubuntu package dash 0.5.12-6ubuntu5.
