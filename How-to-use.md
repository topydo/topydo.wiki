The `topydo` command has a number of subcommands to operate on your todo.txt file. The subcommands are explained in more detail on this wiki.
Each subcommand also responds to the `help` keyword which shows a brief help text:

`topydo add help`

By default, `topydo` uses the todo.txt file in your current directory, unless this is overridden in your configuration or with the `-t` flag. Likewise for completed todo items, they are written to done.txt (or specified with the `-d` flag.

### Command line parameters

topydo's main command accepts the following flags:

* `-c`: Specify an alternative [[configuration]] file. Settings in this file overrides all other configuration files (e.g. in the home directory or the current directory).
* `-d`: Specify an archive file (usually called done.txt) to write completed todo items to.
* `-h`: Print a help message.
* `-t`: Specify an alternative todo.txt file to operate on. This overrides any file location specified in the configuration.
* `-v`: Prints the version and exits.
