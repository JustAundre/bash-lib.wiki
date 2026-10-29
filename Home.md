# Bash Library

## Purpose

Custom functions made to make complex scripts cleaner,
helping move just that much more focus from keeping scripts clean and maintainable,
to scripting the concept.

## Installation

> [!NOTE]
>
> Tweak file paths as necessary!

```bash
# Change CWD to your target project root directory.
cd ~/Projects/project-root/

# Add this repository as a submodule.
git submodule add https://github.com/JustAundre/bash-lib.git bash-lib

# Pull down the newly added submodule.
git submodule update --init --recursive
```

Bash Library is now installed in the `bash-lib/` sub-directory.

## Updates

The version of Bash Library stored in your repository
will *not* automatically update.

To update you must run the below and commit the changes as needed.

```bash
git submodule update --remote --recursive
```

## Usage

To make these commands available to your scripts,
prepend the below @ the top of your script to source all the functions:

```bash
BASE_DIR="$(dirname -- "$(realpath -- "${0}")")"
cd "${BASE_DIR}" || exit 1
[[ -d ./bash-lib ]] || exit 2
for function in ./bash-lib/*.sh; do
	source "${function}"
done
```

## Why Functions?

When executing a script/command (including inside a script),
a PID needs to be allocated and a process needs to be spun up.
Generally, this doesn't have a noticable impact.
However, it becomes very, *very* noticable over a few dozen iterations or more.
