# Filesystems

**The short answer: `fastfind` works on every filesystem. The MFT shortcut works on
exactly one.**

## The walker works everywhere

The default search goes through the operating system, so it works on anything
the OS can mount: NTFS, exFAT, FAT32, ReFS, ext4, APFS, Btrfs, network shares,
Docker volumes, WSL. Verified against ext4 through WSL — 5 matches in 40ms.

Nothing below limits what `fastfind` can search. It is about whether there is a
shortcut available that skips walking altogether.

## The MFT shortcut, and why it is NTFS-only

NTFS keeps a **Master File Table**: one flat table with a ~1KB record per file
on the volume. Each record carries the file's metadata, its **name**, and a
reference to its **parent**. That last part is what makes it special — it means
you can read the table once, sequentially, and reconstruct every full path
without ever opening a directory.

This is the trick WizFile and Everything use, and it is why both are
Windows-only tools.

| Filesystem | A flat table of every file? | Shortcut possible? |
|---|---|---|
| **NTFS** | **Yes** — the MFT, with name *and* parent | **Yes** |
| exFAT | No | No |
| FAT32 | No | No |
| ReFS | B+ trees, format undocumented | Not realistically |
| ext4 | Inode tables — but **no filenames** | Not usefully |
| APFS / HFS+ | Catalog B-tree, names included | In principle |
| Btrfs / XFS | B-trees, same name problem as ext4 | Not usefully |

## exFAT and FAT32

There is genuinely nothing to read. Directory entries live **inside the
directories**, as 32-byte records chained together — a File Directory Entry
(`0x85`), a Stream Extension (`0xC0`), then File Name entries (`0xC1`) holding
fifteen characters each. The File Allocation Table tracks cluster chains, not
files. The allocation bitmap tracks free space, not files.

So enumerating an exFAT volume means walking the directory tree, which is
exactly what `fastfind` already does. The shortcut is not unimplemented here — it does
not exist.

## ext4: the interesting near-miss

ext4 *does* have inode tables, one per block group, and you can scan them fast.
But an ext4 inode stores mode, owner, size, timestamps and block pointers — and
**not the name**. Names live in directory entries, which map a name to an inode
number.

So a full inode scan enumerates every file on the volume and cannot construct a
single path. You would have to walk the directories anyway to build the
name-to-inode map, which defeats the entire purpose.

NTFS is unusual in packing name, metadata and parent reference into one record.

## Using the MFT reader

`internal/ntfs` implements it, and it is deliberately **not** the default:

- Raw volume access (`\.\C:`) needs an **elevated prompt**
- It reads hundreds of megabytes of table to answer a question a scoped walk
  answers in milliseconds

Most of the time you do not want the whole system — you want your own directory.
The reader is there for when the question really is *"somewhere on this 1.8TB
drive"*.

### Three details that bite

Each of these produces plausible-looking numbers rather than an error, so each
has a test:

- **Data-run offsets are signed and relative.** Each run's offset is relative to
  the previous run's start, and a later run can sit *earlier* on the disk. Read
  as absolute or unsigned, you get valid-looking cluster numbers pointing at the
  wrong part of the volume.
- **`clustersPerRecord` is a signed byte.** −10 means 2¹⁰ = 1024 bytes. Read
  unsigned it is 246, and every offset after it is wrong.
- **Every record needs its fixups applied.** NTFS overwrites the last two bytes
  of each sector with a torn-write counter, keeping the originals in an array at
  the top of the record. Skip that step and attribute lengths read as sequence
  numbers, and the parse walks off into nonsense.

## The portable way to be instant

The genuinely cross-filesystem version of the WizFile trick is not raw-device
reading — it is an **index**. Walk once in the background, store the paths, then
queries take microseconds regardless of what the volume is formatted as. That is
what `locate`/`mlocate` do on Linux and what Spotlight does on macOS.

Not implemented here. Worth doing if the whole-drive case becomes common.
