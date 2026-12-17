# Log

**log** - colored logging library for bash scripts

## Description

**log** is a shell function designed to provide easy, colorized logging output
for bash scripts. It supports three log levels: info, warning, and error,
each with distinct colored output for visual differentiation in terminal output.

The function accepts messages either as command arguments or from stdin,
making it flexible for use in pipes and command chains.
Messages are properly formatted with type prefixes and ANSI color codes.

## Notes

All user interface prompts and debug log messages are directed appropriately:

- Info messages (`i`) → stdout
- Warning messages (`w`) → stderr
- Error messages (`e`) → stderr

The function uses ANSI color codes for terminal highlighting:

- Info (i) — Blue background
- Warning (w) — Yellow background
- Error (e) — Red background

Input can be provided either as command arguments or via stdin,
making the function compatible with piped input.

## Synopsis

`log` *TYPE* [ *MESSAGE* [ *MESSAGE* ... ] ]

## Arguments

- *TYPE*
  The logging level/type. Accepts single character values:
  - `i` — Info message (informational, blue-highlighted)
  - `w` — Warning message (warning, yellow-highlighted)
  - `e` — Error message (error, red-highlighted)

- *MESSAGE*
  Message text to log. Optional if reading from stdin.
  Can be multiple space-separated words or a single quoted string.

## Output

Formatted log messages with prefixes and ANSI color codes.

- Info and warning messages include reset codes for color termination
- Output is directed to stdout (info) or stderr (warnings, errors)

## Exit Codes

- **0** — Successful execution.
- **2** — Missing message argument (no input provided).
- **3** — Invalid log type specified (must be i, w, or e).

## Environment Variables

The function uses a global associative array `ansii` containing color codes:

```bash
declare -A ansii
ansii[blue]='\\033[48;5;18m'
ansii[yellow]='\\033[48;5;58m'
ansii[red]='\\033[48;5;88m'
ansii[reset]='\\033[0m'
```

## Demonstration

Displays info, warning and error messages:

```bash
log i "Application started successfully"
log w "Disk space is running low"
log e "Failed to connect to server"
```

Using log with piped input:

```bash
find ~/ -maxdepth 3 | log i
```

Sending multiple messages in 1 command:

```bash
log i "User: ${user}" "Status: ${status}" "From ${SSH_IP}"
```
