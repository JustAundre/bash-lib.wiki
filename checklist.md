# Checklist

**cl-legacy** - plaintext single and multi-selection prompt interface
**cl-new** - interactive single and multi-selection prompt interface

## Description

**cl-legacy** and **cl-new** are shell functions for presenting a menu of selectable items.
They both support single and multi-select mode,
allowing users to choose one or multiple options from a list using
**plaintext numeric input** and **arrow keys/spacebar/enter** respectively.

The function displays a clean, organized menu and accepts user input,
returning validated selections to the calling script.

If a custom title is not specified, the function uses a default prompt.

## Notes

All user interface prompts and debug log messages are directed to stderr,
allowing any generated output to stdout to be safely redirected or piped.

## Synopsis

PS2='*TITLE*' `cl-legacy` [ **-m** | **--multi** ] [ **-o** | **--optional** ] *ITEM* [ *ITEM* ... ]
PS2='*TITLE*' `cl-new` [ **-m** | **--multi** ] [ **-o** | **--optional** ] *ITEM* [ *ITEM* ... ]

## Options

* **-m**, **--multi**
	Enable multi-select mode. Users can select multiple items by entering space-separated numbers.

* **-o**, **--optional**
	Permits submitting without having at least 1 entry selected.

## Arguments

* *ITEM*
	Individual menu items to display. Each item becomes a numbered option.
	Accepts any string value.

## Output

The function echoes the user's selection(s) to stdout.
In single-select mode, returns a single selection.
In multi-select mode, returns null-byte delimited selections.

## Exit Codes

* **0** — Successful execution and valid selection provided.
* **1** — Invalid selection provided or no items supplied.

## Environment Variables

* `PS2`
	Custom title text displayed above the menu items.
	Default is a generic selection prompt.

## Demonstration

Single-select mode:

```bash
result="$(cl-new -t "Choose your favorite color:" "Red" "Green" "Blue" "Yellow")"
echo "You selected: ${result}"
```

Multi-select mode:

```bash
mapfile -td '' results < <(PS2='Select programming languages:' cl-new -m "Python" "JavaScript" "Go" "Rust" "C++")
echo "You selected: ${results[*]}"
```
