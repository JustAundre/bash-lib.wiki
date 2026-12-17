# Perm Fix

**perm-fix** - file permission and ownership modification utility

## Description

**perm-fix** is a shell function that modifies file and directory permissions and ownership
in a controlled, validated manner. It accepts multiple paths and applies specified changes
while validating all parameters before execution.

The function creates non-existent paths, validates user/group names and octal permissions,
and provides detailed logging of all changes including before/after state comparisons.
By default, the function refuses to process symlinks unless explicitly forced.

## Notes

The function requires the `log` library function for error and status messages.
Make sure the `log` function is available in your environment.

All parameters are validated before any file modifications occur:
- User names are checked against the system passwd database
- Group names are checked against the system group database
- Octal permissions must be 3 or 4 digits in range 0-7

Non-existent paths are created automatically with parent directories.

Symlinks are detected and warned about; processing symlinks requires the `-f` flag.

Changes are logged with before/after stat output for audit trails.

## Synopsis

`perm-fix` [ **-m** *MODE* ] [ **-o** *OWNER* ] [ **-g** *GROUP* ] [ **-f** ] *PATH* [ *PATH* ... ]

## Options

- **-m** *MODE*
  Octal file permission mode to apply.
  Accepts 3 or 4 digit octal values (e.g., `755`, `0644`).
  Optional; if omitted, permissions are not modified.

- **-o** *OWNER*
  User name or numeric UID to set as file owner.
  Accepts username or UID.
  Optional; if omitted, ownership is not modified.

- **-g** *GROUP*
  Group name or numeric GID to set as file group.
  Accepts group name or GID.
  Optional; if omitted, group is not modified.

- **-f**
  Force processing of symlinks.
  Without this flag, symlinks trigger a warning and the operation is refused.
  Optional flag; default is to refuse symlink processing.

## Arguments

- *PATH*
  File or directory path to modify. Multiple paths can be specified.
  Non-existent paths are created.

## Output

Status messages and warnings logged via the `log` function.
Changes are logged with before/after permission/ownership state.

## Exit Codes

- **0** — Successful execution on all paths.
- **1** — Invalid parameters (invalid user, group, or mode).
- **2** — Attempted to process symlink without `-f` flag.
- **3** — `chown` operation failed.
- **4** — `chmod` operation failed.

## Environment

- `log`
  Required function for logging. Must be sourced before calling `perm-fix`.

## Demonstration

Set permissions (`-m`) & ownership (`-o`, `-g`) on a node and enabling the processing of symlinks (`-f`). 

```bash
perm-fix -o root -g root -m 000 /etc/shadow
```
