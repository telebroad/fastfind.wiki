# How it works

Barely any of the speed is a cleverer search. It is three things `find` does not
do, and one syscall that is not made.

## Directories are read concurrently

A tree walk is **latency**-bound, not CPU-bound. A worker spends nearly all of
its life blocked inside a directory read, using no core at all. Sizing a worker
pool to the core count — the reflex for compute work — leaves the disk idle
waiting on the few workers that happen to be runnable.

`fastfind` runs **8 workers per allowed core**, because goroutines are cheap enough
that a couple of hundred blocked ones cost a few hundred kilobytes of stack and
nothing else.

The queue is buffered, and a deep tree can still outrun it. A send that would
block walks that directory inline instead — without which a full queue
deadlocks, every worker stuck trying to enqueue with nobody left to drain.

## Reparse points are never followed

Junctions, symlinks, and the virtual trees that Google Drive, OneDrive and
Dropbox project are all **reparse points**.

Windows leaves junctions all over a user profile — `Application Data` and
`My Documents` point back at their own parents — so a walk that follows them
never terminates. Go's `fs.ModeSymlink` does **not** cover directory junctions,
which is why the attribute bit has to be checked directly.

Worse than not finishing: descending into a cloud provider's projection asks
that service to **materialise every file it is holding remotely**. That is how a
search for a source file ends up pulling gigabytes over the network.

## What holds most of the files is skipped

On a development machine `node_modules` alone is usually a clear majority of
every file present, and almost never what is being looked for. `-all` turns the
skipping off.

## The change that mattered most

None of the three above. The reparse check originally called
`GetFileAttributes` on every directory — one extra syscall per directory, on a
walk with hundreds of thousands of them.

Windows had already returned that data. `os.ReadDir` is backed by
`FindFirstFile`/`FindNextFile`, which return the full attribute word for every
entry, and Go keeps it: the `FileInfo` from a `DirEntry` is filled in from that
scan rather than from a fresh stat. So `entry.Info()` costs nothing.

Deleting that one redundant call took a 1.9-million-entry profile scan from
**36.6 seconds to 4.2 seconds**.

## The grep runs inside the walk

Content search does not wait for the walk to finish. Each matched file is
scanned on the goroutine that found it, so the search completes about when the
walk does rather than starting then.

Printing stays on **one** goroutine. `os.Stdout` is not safe to write from
several at once, and interleaved writes splice two files' lines together in a
way that looks like a bug in the search rather than in the printing.

## It leaves a core alone

The default is **every core but one**. A file search is something you run while
doing something else, and taking the whole machine to save a second is a bad
trade — the editor stutters, the build crawls, and the search was going to
finish either way. One core in reserve costs almost nothing here, because the
walk is latency-bound and the cores sit idle waiting on the disk regardless.

`-cores n` sets it explicitly, and it caps `GOMAXPROCS` rather than only the
worker count — so `-cores 2` genuinely stays out of the way instead of running
sixteen workers on two cores' worth of scheduling.
