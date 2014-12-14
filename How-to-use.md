The `topydo` command has a number of subcommands to operate on your todo.txt file. The subcommands are explained in more detail on this wiki. The most comman subcommands are `add` and `do`.

Each subcommand also responds to the `help` keyword which shows a brief help text:

`topydo add help`

By default, `topydo` uses the todo.txt file in your current directory, unless this is overridden in your configuration or with the `-t` flag. Likewise for completed todo items, they are written to done.txt (or specified with the `-d` flag.

### Todo identifiers

Each todo item is assigned a identifier, by default this is the **line number** on which the item appears in the todo.txt file. These numbers are printed with the `ls` subcommand, and you can use these numbers to operate on a todo item. For example, to mark a todo item 3 as completed, simply type:

`topydo do 3`

Note that line numbers are volatile, marking items as complete, or sorting the todo.txt file changes the order and thus the identifier of each todo.txt item is the next invocation of topydo. In a future version of topydo (master branch), more robust identifiers can be used.

Besides line numbers, items can also be identified with a **regular expression**. This only works when the expression leads to a single todo item, ambiguous expressions won't work (and obviously, expressions with no match neither work).

So to complete a task with _taxes_:

`topydo do taxes`

would mark the item _Pay my taxes_ as complete.

### Overall command line parameters

topydo's main command accepts the following flags:

* `-c`: Specify an alternative [[configuration]] file. Settings in this file overrides all other configuration files (e.g. in the home directory or the current directory).
* `-d`: Specify an archive file (usually called done.txt) to write completed todo items to.
* `-h`: Print a help message.
* `-t`: Specify an alternative todo.txt file to operate on. This overrides any file location specified in the configuration.
* `-v`: Prints the version and exits.
