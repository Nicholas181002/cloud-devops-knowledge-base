# Memory Management

## free

Display physical memory and swap usage.

free -h
free -m
free -g
free -s 2

-h : Human-readable sizes
-m : Display MiB
-g : Display GiB
-s : Refresh at specified interval

## Memory Output

total : Total usable memory
used : Memory considered in use
free : Completely unused memory
shared : Shared memory
buff/cache : Buffers and cache
available : Estimated memory available for apps

## Related Commands

top
htop
vmstat 2
cat /proc/meminfo
ps aux --sort=-%mem

## Important Notes

Low free memory does not always indicate
a problem because Linux uses RAM for caching.

Available memory is usually more useful
when assessing memory pressure.

Swap is disk-backed and slower than RAM.
