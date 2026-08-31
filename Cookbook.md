# Cookbook

## Finding files

```bash
ff cache.go                  # anywhere below here, name contains "cache.go"
ff '*.pem'                   # a glob, matched against the whole name
ff -home '*.pem'             # the whole user profile
ff -in D:\backups invoice    # somewhere specific
ff -d node_modules           # directories only — where are they all?
ff -f '*.log' -max 20        # files only, stop after twenty
```

A **name** pattern matches anywhere in the name and ignores case. Give it `*`,
`?` or `[` and it becomes a glob against the whole name — so `cache.go` finds
`ipInfoCache.go`, while `'*.pem'` does not match `server.pem.bak`.

## Searching inside files

`-g` switches to contents. From there the flags mean what they mean in `grep(1)`.

```bash
ff -g 'func main'                 # every match, with the file it is in
ff -g 'func main' -name '*.go'    # only inside Go files
ff -g TODO -i -n                  # ignore case, show line numbers
ff -g panic -l                    # just the files, one per line
ff -g 'err != nil' -c             # count matching lines per file
ff -g Deprecated -C 2             # two lines of context either side
ff -g 'computed(' -F              # a literal, not a regex
ff -g '^import' -w                # whole words only
ff -g test -v -name '*.go'        # lines that do NOT match
```

A **content** pattern is a regex and is case-**sensitive** by default. That is
grep's rule, kept on purpose: muscle memory is worth more than being internally
consistent with the name search, which ignores case.

## Composing with other tools

Exit status follows grep — 0 found, 1 not found, 2 bad usage.

```bash
ff -q -f '*.pem' && echo "keys present"
ff -0 -q '*.tmp' | xargs -0 rm
ff -g TODO -l | wc -l
ff -abs -q '*.go' > all-go-files.txt
```

`-q` drops the summary line so only paths reach stdout. `-abs` prints absolute
paths rather than paths relative to the search root. `-0` separates with NUL for
`xargs -0`, which is what makes paths containing spaces safe.

## Searching more, or less

```bash
ff -all node_modules         # do not skip anything
ff -hidden '*.env'           # descend into dot-directories too
ff -cores 2 -g pattern       # leave the rest of the machine alone
```

Skipped unless `-all`: `node_modules`, `.git`, `.angular`, `.next`, `.nuxt`,
`.gradle`, `.venv`, `venv`, `__pycache__`, `vendor`, `target`, `dist`, `build`,
`Windows`, `WinSxS`, `$Recycle.Bin`, `System Volume Information`.

A dot-file that **matches** is always reported — searching for `.env` means it.
`-hidden` only controls whether dot-**directories** are descended into.

## Things that will catch you once

**The pattern is a substring, not an exact name.** `ff cache.go` also finds
`ipInfoCache.go`. Use a glob if you want the whole name matched.

**A code snippet is not a valid regex.** `ff -g 'computed('` fails, because an
unclosed paren is a broken pattern. `-F` treats it literally, and the error
message says so rather than leaving you to work it out.

**`-q` hides the summary, not the results.** If you want the timing line but no
paths, you are probably after `-l` or `-c`.
