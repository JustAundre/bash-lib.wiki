# Confirm

**confirm** - interactive yes/no confirmation prompt

## Description

**confirm** is a shell function that presents a user with a yes/no confirmation prompt.
The function repeatedly prompts the user until a valid response (y, Y, n, or N)
is provided, ensuring robust user confirmation work flows.

The prompt is displayed clearly with a question mark and [y/n] options,
and the function communicates the user's choice via exit code.

## Notes

All user interface prompts and debug log messages are directed to stderr,
allowing generated output to be safely redirected or piped.

Invalid responses trigger a screen clear and re-prompt,
providing a clean user experience.

The function uses `read -re` to support line editing with backspace
and other standard terminal editing features.

## Synopsis

`confirm` *PROMPT_TEXT*

## Arguments

* *PROMPT_TEXT*
	The question or prompt to display to the user.
	Accepts any string value.
	Example: `"Do you want to delete this file"`

## Output

No output is generated. The function communicates via exit code.
A prompt is displayed to stderr.

## Exit Codes

* **0** — User confirmed with 'y' or 'Y'.
* **1** — User declined with 'n' or 'N'.

## Environment Variables

* `preprompt_msg`
	Optional message displayed before the confirmation prompt.
	Useful for providing context or displaying previous information.

## Demonstration

Basic confirmation in a script:

```bash
if confirm "Do you want to proceed?"; then
	# Insert dangerous logic that should require confirmation.
fi
```
