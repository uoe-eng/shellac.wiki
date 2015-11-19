TIP: As with `cmd` you can override many of the public instance variables such as `prompt`, `intro` etc.  You probably also want to consider overriding the `emptyline` method.  See [[cmd|http://docs.python.org/2/library/cmd.html#cmd.Cmd.prompt]] for examples.

## Simple Commands

Begin by importing the module:

```python
import shellac
```

This will give you access to the main `shellac.Shellac` class, which you will need to override with your own class, as well as some helper functions.

You can now construct the nested hierarchy which contains the commands and sub-commands for your program.  These must begin with `do_` (to be distinguished from other non-hierarchy objects in your class).

If you wish to create a command in your hierarchy that will contain other commands, it should be created as a `class`.  For commands which will actually do something, it is best to create `methods` (or classes with a `__call__` method defined).  It is not possible to have a command that both runs (with arguments) and also has nested sub-commands.

Callable commands will be passed `args` which contains all text following them on the command-line.

For example, we want a program with 2 top-level commands, `user` and `exit`.  `user` will hold sub-commands, so is a `class`,  while `exit` will be run and so is a `method`:

```python
import shellac
import sys

class myShellac(shellac.Shellac):

    class do_user():
        pass

    class do_group():
        pass

    def do_exit(self, args):
        return
    do_EOF = do_exit()

if __name__ == "__main__":
    if len(sys.argv) > 1:
        myShellac().onecmd(' '.join(sys.argv[1:]))
    else:
        myShellac().cmdloop()
```

You should see tab-completion working when you run this command.  Additionally, the +do_exit+ function is mapped to `do_EOF`, so ctrl-D will also cause the program to exit.

Additionally, shellac tries to handle ctrl-C, and provides an optional `ctrl_c` method which can be overridden to provide a hook to this key-press. 

The extra code examining `sys.argv` will look for any arguments passed to the script when run from the command-line, and if presented inside the command shell.

## Sub-Commands

Now we want to add some sub-commands to our do_user class:

```python
class myShellac(shellac.Shellac):

    class do_user():
        def do_add(self, args):
            print("Added user " + args)

        def do_remove(self, args):
            print("Removed user " + args)

    class do_group():
        pass
```

Now run it:

```
(Cmd) user add foo
Added user foo
```

## Extended Completions

Up until now, completion has simply shown a list of all sub-commands (nested classes/methods) of the current command.

In this example, for the `remove` function, we want to tab-complete from the list of existing users in our imaginary user database.  Let us assume that we have a function called `list_users` which will query our database and return a list of user accounts (for now we will simply return a static list):

```python
def list_users(token):
    return [x + ' ' for x in ['alice', 'bob', clive'] if x.startswith(token)]
```

We'll put this at the top of our example code, but it could of course be imported from another module.

It is up to your function to return an appropriate list, carrying out any filtering, as in this example.  In many cases you will be making a call to a command, service or protocol which can filter for you (`ls`, `ldap`, `SQL` etc).

However for other cases, `shellac` offers a function `complete_list`.  This provides some quick short-hand to wrap a list and handle tab-completion:

```python
def list_users(token):
    return shellac.complete_list(['alice', 'bob', 'clive'], token)
```

`shellac` offers a `@completer` decorator to specify external function(s) which should be called to complete for a particular part of the hierarchy.  You can specify as many of these as you like, and the lists returned by each function called will be joined together before being presented as complete options.

```python

class do_user():
    ...

    @shellac.completer(list_users)
    do_remove(self, args):
        print("Removed user " + args)
```

Whichever method of completion you choose, if we run it we can see it completing from the list_users function:

```
(Cmd) user remove <Tab>
alice bob clive

(Cmd) user remove a<Tab>
(Cmd) user remove alice
```

It is important to note that although you are handed back a list of completions, you can opt to type any text, and this will be used as commands or arguments, which may or may not be valid.
