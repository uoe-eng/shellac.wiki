`shellac` is an extension of the standard python library [[cmd|http://docs.python.org/2/library/cmd.html]], which aims to offer an alternative approach to nesting commands to that currently offered by `cmd`.

In `cmd`, the command-line entered is assumed to be a single **command** followed by a string containing **arguments** to that command.  This makes it difficult to call strings of nested commands without operating in a modal manner, where each command is its own class inheriting from `cmd`.

`shellac` is different.  It supports nested commands by evaluating for you whether the items provided on the command-line are commands, sub-commands or arguments.  It allows you to flexibly build a hierarchy to your own specification, without needing to have a complex understanding of the innards of either `shellac` or `cmd`.

With `cmd`:

``
(Cmd) alpha bravo charlie
``

Is the **command** `alpha` with the **arguments** `bravo charlie`

With `shellac`, this same command could be configured to be any one of:
* **Command**: `alpha`, **Arguments**: `bravo charlie`
* **Command**: `alpha bravo`, **Arguments**: `charlie`
* **Command**: `alpha bravo charlie` (no Arguments)

`shellac` supports full tab-completion, by default returning all the sub-commands of the 'current' command.  However it also extends this to allow tab-completion based on your own functions.  This allows you to tab-complete from queries to data sources, command-line tools or other python data structures simply by specifying a function which will perform this query and return a list of possible completions.

