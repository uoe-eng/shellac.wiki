`shellac` is an extension of the standard python library [[cmd|http://docs.python.org/2/library/cmd.html]], which aims to offer an alternative approach to nesting commands to that currently offered by `cmd`.

In `cmd`, the command-line entered is assumed to be a single **command** followed by a string containing **arguments** to that command.  This makes it difficult to call strings of nested commands without operating in a modal manner, where each command is its own class inheriting from `cmd`.

`shellac` is different.  It supports nested commands by evaluating for you whether the items provided on the command-line are commands, sub-commands or arguments.  It allows you to flexibly build a hierarchy to your own specification, without needing to have a complex understanding of the innards of either `shellac` or `cmd`.
