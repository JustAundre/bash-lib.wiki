# Bash Library

Custom functions made to make complex scripts cleaner,
helping move just that much more focus from keeping scripts clean and maintainable,
to scripting the concept.

## Installation

```bash
# Change CWD to your target project root directory.
cd ~/Projects/project-root/

# Add this repository as a submodule.
git submodule add https://github.com/JustAundre/bash-lib.git bash-lib

# Pull down the newly added submodule.
git submodule update --remote --init --recursive
```

Bash Library is now installed in the `bash-lib/` sub-directory.
(*Relative to your project root*)

## Usage

To make these commands available to your scripts,

Given the below:

```txt
project-root/
	-> bash-lib/
	-> scripts/
		-> test.sh
		-> another-script.sh
	-> main.sh
```

Prepend the below @ the top of your script to source all the functions:

(Tweak the paths as necessary.)

```bash
BASE_DIR="$(dirname -- "$(realpath -- "${0}")")"
cd "${BASE_DIR}" || exit 1
[[ -d './bash-lib' ]] || exit 2
for function in ./bash-lib/*.sh; do
	source "${function}"
done
```

## Why Functions?

When executing a script/command (including inside a script),
a PID needs to be allocated, & a process needs to be spun up.
*Generally*, this doesn't impact performance noticibly
when a human is typing commands manually,
**but**, it'll matter once you start to put stuff in quick loops.
