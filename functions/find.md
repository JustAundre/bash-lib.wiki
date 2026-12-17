# Find

**find** - extended file search with ephemeral directory exclusion

## Description

**find** is a shell function that wraps the standard `find` command
with enhanced functionality to exclude ephemeral system directories.

The function provides a shorthand `-xephem` flag that automatically excludes
temporary, runtime, and system directories commonly irrelevant to user searches.
This reduces noise in search results and improves performance when searching
user-writable directories.

All non-matching arguments are passed directly to the standard `find` command,
preserving full compatibility with standard find syntax and options.

## Notes

The `-xephem` flag expands to exclude the following directories:\

- `/tmp` and `/tmp/*`
- `/run` and `/run/*`
- `/dev` and `/dev/*`
- `/proc` and `/proc/*`
- `/sys` and `/sys/*`
- `/var/run` and `/var/run/*`
- `/var/lock` and `/var/lock/*`
- `/var/tmp` and `/var/tmp/*`

All other arguments are passed through to the standard `find` command unchanged,
maintaining full access to find's complete option set.

## Synopsis

`find` [ **-xephem** ] [ *find_options* ... ]

## Options

- **-xephem**
  Exclude ephemeral system directories from the search.
  Useful for searching user-owned files without traversing system areas.
  This is a custom option; all other options are standard `find` options.

## Arguments

All other arguments are passed directly to the `find` command.
Refer to the `find` manual page for comprehensive option documentation.

## Output

Standard `find` output. All results are sent to stdout.

## Exit Codes

- **0** — Successful execution.
- Non-zero — Error from the underlying `find` command.

## Demonstration

Search for `.log` files (excluding ephemeral directories):

```bash
find / -name "*.log" -xephem
```
