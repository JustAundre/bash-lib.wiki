# Reconfig

**reconfig** - key-value configuration file management utility

## Description

**reconfig** is a shell function designed to manage key-value pairs in configuration files.
It provides a structured approach to adding, updating, or appending configuration entries
with customizable delimiters and duplicate-handling strategies.

The function validates the target configuration file (creating it if requested),
detects duplicate entries, and applies the specified action (replace, append, or abort)
when duplicates are found. Comments and commented-out entries are preserved.

## Notes

The function requires the `log` library function for error messages.
Make sure the `log` function is available in your environment.

Duplicate detection ignores commented lines (lines starting with `#`),
allowing commented-out entries to coexist with active configuration.

The delimiter can be any character or string, making the function useful for
configuration files with various formatting conventions (`:`, `=`, space-separated, etc.).

Non-existent configuration files can be automatically created with the `-p` flag.

## Synopsis

`reconfig` [ **-d** *DELIMITER* ] [ **-x** *EXCEPTION* ] [ **-p** ] *KEY* *VALUE* *FILEPATH*

## Options

* **-d** *DELIMITER*
	Character or string used to separate keys from values in the configuration file.
	Accepts any string value.
	Default is a space character.

* **-x** *EXCEPTION*
	Action to take when a duplicate key is detected in the configuration file.
	Accepts one of:
	* `replace` — Replace the existing entry with the new value.
	* `append` — Add a new entry without removing the old one.
	* `abort` — Stop execution and return an error (default).

* **-p**
	Create the configuration file and parent directories if they do not exist.
	Without this flag, non-existent files trigger an error.
	Optional flag; default is to require existing files.

## Arguments

* *KEY*
	Configuration key to set. Accepts any string value.
	Used as the unique identifier for duplicate detection.

* *VALUE*
	Value to assign to the key. Accepts any string value.
	Can be empty.

* *FILEPATH*
	Path to the configuration file to modify.
	Must exist or `-p` flag must be specified.

## Output

When successful with duplicate replacement, echoes the new key-value pair to stdout.
Error messages are logged via the `log` function to stderr.

## Exit Codes

* **0** — Successful execution (entry added, replaced, or appended).
* **1** — Invalid exception mode specified or other parameter error.
* **2** — Duplicate key found and exception mode is 'abort'.
* **3** — Configuration file does not exist and `-p` flag not specified.

## Demonstration

Add a new key-value pair to a configuration file:

```bash
reconfig -d '=' -x abort KEY "value" /etc/app.conf
```

Replace an existing configuration entry:

```bash
reconfig -d ':' -x replace hostname "newhost.local" /etc/network/config
```

Append duplicate keys instead of rejecting them:

```bash
reconfig -d ' ' -x append "log.destination" "/var/log/app.log" ~/.apprc
```

Create configuration file if it doesn't exist:

```bash
reconfig -p -d '=' -x replace "db.host" "localhost" /etc/myapp.conf
```

Manage environment-style configuration:

```bash
reconfig -d '=' -x replace "DATABASE_URL" "postgresql://localhost/mydb" /etc/environment
```

Managing hosts file entries:

```bash
reconfig -d ' ' -x replace "127.0.0.1" "localhost.localdomain" /etc/hosts
```
