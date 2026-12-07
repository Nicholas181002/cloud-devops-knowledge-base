# Tar

## Purpose

Combine files and directories into archives.
Supports compression through additional options.

## Common Flags

-c : Create archive
-x : Extract archive
-v : Verbose output
-f : Specify archive filename
-z : Gzip compression
-j : Bzip2 compression
-J : XZ compression
-t : List archive contents
-C : Change working directory

## Examples

tar -cvf backup.tar documents/
tar -xvf backup.tar
tar -czvf backup.tar.gz documents/
tar -xzvf backup.tar.gz
tar -cjvf backup.tar.bz2 documents/
tar -cJvf backup.tar.xz documents/
tar -tvf backup.tar
tar -xvf backup.tar -C /tmp/

## Related Commands

gzip file.txt
gunzip file.txt.gz

## Important Notes

Tar alone does not compress files.

.tar : Archive
.tar.gz : Gzip-compressed archive
.tar.bz2 : Bzip2-compressed archive
.tar.xz : XZ-compressed archive

Inspect unfamiliar archives before extracting.
