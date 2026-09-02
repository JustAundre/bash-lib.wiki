# reconfig

> A.K.A. "Reconfigure"

A command to quickly reconfigure configuration files that follow a simple **`(key)[separator](value)`** pair format.

Command opts:

- `-d`: Defaults to the space character if undefined;
	defines the delimiter for separating the key and the value and may take a multi-character string.
- `-x`: Defines the method of handling duplicate keys in the same file.
	Requires a string argument of one of the below:
	- "replace": will delete all of the previous entries
		of the duplicate key and append to the bottom.
	- "append": ignore the duplicates and continue to add the entry.
	- "abort": exit if a duplicate is detected.
- `-p`: In the event a non-existent filepath is provided,
	using this opt will create said file and all preceding, non-existent parents as needed.
