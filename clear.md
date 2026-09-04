# Clear

**clear** - advanced terminal screen clearing function

## Description

**clear** is a shell function that clears the terminal screen and moves the cursor
to the home position (top-left corner). Unlike the standard `clear` command,
this implementation uses an alternative approach that fills the screen with newlines
before resetting the cursor position,
allowing users to scroll back up to read potentially missed information.

The function is exported for use in sub-shells and script environments.

## Notes

This function provides a portable alternative to the standard `clear` command,
which may behave inconsistently across different terminal emulators or systems.

The approach works by:

1. Generating a sequence of newlines equal to the terminal height
2. Printing all newlines at once
3. Moving the cursor to the home position

## Synopsis

`clear`

## Options

This function accepts no arguments or options.

## Output

Prints the minimum amount of newlines needed to push all existing text off the terminal,
and positions the cursor in the top left corner (0, 0).

## Exit Codes

* **0** — Successful execution.

## Variables

The function relies on:

* `LINES` (from `tput lines`)
	Current height of the terminal in lines. Determined dynamically at runtime.
