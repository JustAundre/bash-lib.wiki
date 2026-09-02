# find

Adds a practical opt to the `find` command for e**x**cluding some paths generally not needed in the scanning of the filesystem (**ephem**eral paths), the `-xephem` opt. See the full list of paths excluded below:

- `/tmp`
- `/run`
- `/proc`
- `/sys`
- `/var/run`
- `/var/lock`
- `/var/tmp`
