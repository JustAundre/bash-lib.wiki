# Pause

**pause** - interactive pause with auto-resume timeout

## Description

**pause** is a shell function that pauses script execution and waits for user input.
The function displays a visual pause prompt and automatically resumes after a configurable
timeout period if no input is provided.

This is useful for interactive scripts that need to allow users to review output
before proceeding, while still providing an automatic progression for automated
or long-running processes.

## Notes

The pause prompt displays a countdown timer, informing users how many seconds
remain before automatic resumption.

The function accepts any keyboard input to trigger immediate resumption,
making it convenient for both manual and automated execution contexts.

## Synopsis

`pause` [ *SECONDS* ]

## Arguments

- *SECONDS*
  Timeout duration in seconds before auto-resuming.
  Accepts positive integer values.
  Default is `10` seconds.

## Output

Displays a pause prompt with emoji indicators and countdown timer to stderr.
Logs a resume message using the `log` function.

## Exit Codes

- **0** — Successful execution (user input or timeout reached).

## Environment

- `log`
  Required function for logging. Must be sourced before calling `pause`.

## Demonstration

Pause for 10 seconds (default):

```bash
log i "Review the important output below before continuing:" 'Lorem Ipsum...'
pause
log i "Proceeding execution of script..."
```

Pause in a loop with step-by-step execution (w/ non-default length):

```bash
for file in /data/*; do
	log i "Processing ${file}..."
	# Insert logic to process the file
	pause 5
done
```
