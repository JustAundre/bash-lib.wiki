# Checklist

**checklist** - interactive single or multi-select prompt interface

## Description

**checklist** is a shell function designed to present users with an interactive menu
of selectable items. It supports both single-select and multi-select modes,
allowing users to choose one or multiple options from a numbered list.

The function displays a clean, organized menu and accepts user input,
returning validated selections to the calling script.

If a custom title is not specified, the function uses a default prompt.

## Notes

All user interface prompts and debug log messages are directed to stderr,
allowing any generated output to stdout to be safely redirected or piped.

The function uses bash's `getopt` for robust argument parsing and validates
user selections against the available menu items.

## Synopsis

`checklist` [ **-m** | **--multi** ] [ **-t** *TITLE* | **--title** *TITLE* ] *ITEM* [ *ITEM* ... ]

## Options

* **-m**, **--multi**
	Enable multi-select mode. Users can select multiple items
	by entering space-separated numbers.
	Default is single-select mode.

* **-t** *TITLE*, **--title** *TITLE*
	Custom title text displayed above the menu items.
	Accepts any string value.
	Default is a generic selection prompt.

## Arguments

* *ITEM*
	Individual menu items to display. Each item becomes a numbered option.
	Accepts any string value.

## Output

The function echoes the user's selection(s) to stdout.
In single-select mode, returns a single selection.
In multi-select mode, returns null-byte delimitated selections.

## Exit Codes

* **0** — Successful execution and valid selection provided.
* **1** — Invalid selection provided or no items supplied.

## Environment Variables

* `ui`
	Optional file descriptor for directing UI output to stderr.
	If not set, the function creates one automatically.

* `preprompt_msg`
	Optional message displayed before the menu title.
	Useful for displaying context or previous prompts.

## Demonstration

Single-select mode:

```bash
result="$(checklist -t "Choose your favorite color:" "Red" "Green" "Blue" "Yellow")"
echo "You selected: ${result}"
```

Multi-select mode:

```bash
mapfile -td '' results < <(checklist -mt "Select programming languages:" "Python" "JavaScript" "Go" "Rust" "C++")
echo "You selected: ${results[@]}"
```
