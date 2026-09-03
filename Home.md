# fastfind

Find files by name, or search inside them, without waiting. Installs as `fastfind`.

```
fastfind cache.go                       find by name, under the current directory
fastfind -g 'func main' -name '*.go'    search file contents, like grep -r
fastfind -home '*.pem'                  the whole user profile
```

Measured against GNU `find` on the same tree, returning the same 165 results:

| | `find` | `fastfind` |
|---|---|---|
| A Go module cache | 11.8s | **1.1s** |
| A 1.9M-entry user profile | — | **4.2s** (~450k entries/sec) |
| One file in a mid-sized repo | — | **15ms** |

## Pages

- **[[Installation]]** — install, build, upgrade
- **[[Cookbook]]** — the commands worth remembering
- **[[How it works]]** — why it is faster, and the one change that mattered most
- **[[Filesystems]]** — NTFS, exFAT, ext4, and why the MFT trick is NTFS-only
- **[[AI agents]]** — making `fastfind` the default search for Claude Code, Codex and Gemini

## The short version

Three things separate it from `find`, and only the first is about speed:
directories are read **concurrently**, **reparse points are never followed**, and
the directories holding most of the files and none of the answers are **skipped**.

The single biggest win was none of those: the reparse check reads the attribute
word `FindNextFile` already returned, rather than asking Windows again with
`GetFileAttributes`. Deleting that one syscall per directory took a user-profile
scan from 36.6s to 4.2s.
