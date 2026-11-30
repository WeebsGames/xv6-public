# CS 461 HW7 Handoff

This note summarizes the discussion about HW7 so work can continue in another environment. It is a handoff summary, not a verbatim chat transcript.

## Assignment

Homework: implement an ISO 9660 filesystem driver in xv6. Due at the start of class on December 1, 2026. The assignment has four equally weighted steps:

1. List the ISO root directory accurately through `ls`.
2. Populate each ISO entry's inode metadata (type and size).
3. Read actual file contents from ISO extents.
4. List and access nested directories and their files.

## Mental Model

- The empty xv6 directory is the **mount point**, not the source of ISO files.
- QEMU attaches `smalllinux.iso` as a separate disk (`-hdc` in the Makefile). xv6 creates the `cdrom` device node; the ISO driver reads device `2`.
- The ISO image is a filesystem stored in raw blocks. It is not represented by one xv6 inode. Individual ISO files and directories are represented by in-memory xv6 inodes when looked up.
- `struct dirent` in `fs.h` is `{ uint inum; char name[DIRSIZ]; }`. `readi` translates ISO directory records into these entries.
- `struct iso9660_dir_s` in `iso9660.h` is an on-disk ISO directory record. It contains `file_flags`, `size`, `extent`, filename length, and filename bytes. `ISO_DIRECTORY` is a bit in `file_flags`; test it with a bitmask.
- In `struct inode`, `dev` identifies the device; `mounted_dev == 0` means not a mount point, and this repo sets it to `2` for the ISO/procfs mount. Check nonzero to recognize a mount point.
- For the ISO driver, `ip->addrs[0]` stores the start byte address of that inode's data: `extent * ISO_BLOCKSIZE`. For the ISO root, `iso9660fsinit()` stores the PVD root extent and size on the mount-point inode. In `readi`, that same inode arrives as `ip`, so use `ip->addrs[0]` and `ip->size`; no global PVD variable is needed for those values.
- `entry->extent` points to the entry's file/directory contents. It does not identify the directory record. `volume_sequence_number` identifies a volume in a volume set; it is not an inode number.
- Suggested synthetic ISO inode number: the absolute byte address of the record, `directory_start_byte + record_position`. `directory_start_byte` is the current directory inode's `ip->addrs[0]`; `record_position` advances by each record's variable `entry->length`. Thus set `de->inum = addr + pos`, not `addr - pos` and not a constant. Later, `ipopulate` can use `ip->inum` to locate the record again.
- `readi`'s `offset` is the byte position in xv6's stream of `struct dirent` records, not an ISO disk byte offset. To service a request, a straightforward approach is to rescan the ISO directory and select record index `offset / sizeof(struct dirent)`.
- ISO directory records have variable lengths. A zero length can mark padding to the next 2048-byte ISO logical block, not necessarily end-of-directory. At actual EOF, `readi` should return `0`.
- `read_block_range` takes 512-byte xv6 block numbers. Convert a byte address with `/ BSIZE`; ISO extents are in 2048-byte blocks, hence `extent * ISO_BLOCKSIZE` for byte offsets.

## Earlier Code Review: `iso9660fs.c`

This review describes an earlier code snapshot. The current implementation status below supersedes it.

1. **Unsafe first filename copy:** At the `offset == 0` path, `entry->filename.len - 2` is used as the copy length. ISO `.` and `..` records have a one-byte special identifier, so subtracting two can produce a negative length that becomes a huge `memmove` size. Handle the special records as literal `.` and `..`; strip `;1` only from ordinary names.
2. **Step 2 is not implemented:** `iso9660fs_ipopulate()` still assigns every inode `T_FILE` and size 100. Use `ip->inum` to read the corresponding ISO directory record. Set type from `entry->file_flags & ISO_DIRECTORY`, size from `entry->size`, `nlink`, data start in `ip->addrs[0] = entry->extent * ISO_BLOCKSIZE`, and finally `I_VALID`.
3. **First entry has the wrong inode number:** The `offset == 0` path uses `de->inum = 1`, but later records use `addr + pos`. Use the record byte address consistently so `ipopulate` can find every record.
4. **Initialize the whole name field:** The current copies only write part of `de->name`; clear/pad the fixed `DIRSIZ` field before copying, and keep it bounded.
5. **EOF after scan:** If the loop exhausts the directory without a matching record, return `0`, not the final `-1` error return.
6. **Root setup is partly in place:** `iso9660fsinit()` assigns `mounted_dev = 2`, root `addrs[0]`, and root size from the PVD. The empty `if (ip->mounted_dev != 0)` in `readi` does not itself need a global lookup when those inode fields are populated.
7. **Directory buffer limitation:** `readi` uses a fixed 4096-byte buffer and rejects larger directories. This may be adequate for the assignment image, but the limit should be kept in mind. The current code also loads this directory buffer before distinguishing files from directories; separate that path when implementing file contents in Step 3.

A sensible next sequence is: unify directory scanning for every `offset`; safely map names and special entries; assign `addr + pos`; return 0 at EOF; then implement `ipopulate` using the synthetic record address and test `ls mnt` for correct names, types, and sizes.

## Current Implementation Update (2026-11-29)

The recent conversation covered Step 3 file reads. The current `T_FILE` branch now:

- Returns 0 when `offset >= ip->size`.
- Computes `remaining = ip->size - offset` and `to_read = min(size, remaining)`, so it respects both the caller's requested byte count and EOF. A caller may request fewer bytes than one block, and a file may end partway through a block.
- Starts from `ip->addrs[0] + offset`, then loops across blocks. `bp->data + block_offset` selects the source bytes within a disk block; `dst + copied` selects where to append each chunk in the output buffer. It releases each buffer with `brelse(bp)` and returns the copied byte count.

The earlier direct cast of `ip->inum` to `struct iso9660_dir_s *` has been replaced with a block read in `iso9660fs_ipopulate()`. One remaining correctness risk is that it reads only one 512-byte block. An ISO directory record can cross a 512-byte boundary, so read two adjacent blocks before parsing, then point to `buffer + (ip->inum % BSIZE)`.

Another remaining issue: `iso9660fs_readi()` reads the directory buffer before checking whether the inode is a directory. This makes file reads unnecessarily read the file extent into `dirbuff` and can reject a file larger than that fixed buffer before the file-read loop runs. Move that directory-only setup into the `T_DIR` branch.

Step 4 is still outstanding: verify mount-point/root handling and support listing and reading nested directories. The `mounted_dev` conditional in `readi` is currently empty; the mount point already has its PVD root extent and size stored by `iso9660fsinit()`, but test the root and nested paths.

## Validation Status

- An earlier editor error check reported no errors in `iso9660fs.c`.
- An earlier `make` attempt stopped parsing `.depend` with `*** missing separator`.
- The latest recorded `make qemu` exited successfully. Runtime checks are still needed for `ls mnt`, `cat mnt/INDEX.HTML`, and nested-directory access. The earlier trap 14 was explained by dereferencing the synthetic disk-byte offset as a pointer; the current code reads the containing block first, but needs the two-block boundary fix above.
