The `topydo` command has a number of subcommands to operate on your todo.txt file. The subcommands are explained in more detail on this wiki. The most common subcommands are `add` and `do`.

Each subcommand also responds to the `help` keyword which shows a brief help text:

`topydo add help`

By default, `topydo` uses the todo.txt file in your current directory, unless this is overridden in your configuration or with the `-t` flag. Likewise for completed todo items, they are written to done.txt (or specified with the `-d` flag.

### Todo identifiers

Each todo item is assigned a identifier, by default this is the **line number** on which the item appears in the todo.txt file. These numbers are printed with the `ls` subcommand, and you can use these numbers to operate on a todo item. For example, to mark a todo item 3 as completed, simply type:

`topydo do 3`

Note that line numbers are volatile, marking items as complete, or sorting the todo.txt file changes the order and thus the identifier of each todo.txt item is the next invocation of topydo. For this reason, topydo (version 0.2 and newer) can be configured to generate 3 or 4 character codes that uniquely identify a task. You can enable this with setting the `identifiers` setting in the configuration file:

    [topydo]
    ; identifiers = linenumber ; default
    identifiers = text

With [[ls|ls (subcommand)]] you can see the text codes for each item. These codes are not prone to sorting or shifting items, they only change when the todo text changes (which is less common). Note that you can no longer identify items by their line number anymore with this setting enabled.

Besides line numbers and text codes, items can also be identified with a **regular expression**. This only works when the expression leads to a single todo item, ambiguous expressions won't work (and obviously, expressions with no match neither work).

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
