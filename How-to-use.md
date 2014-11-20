The `topydo` command has a number of subcommands to operate on your todo.txt file. The subcommands are explained in more detail on this wiki.
Each subcommand also responds to the `help` keyword which shows a brief help text:

`topydo add help`

By default, `topydo` uses the todo.txt file in your current directory, unless this is overridden in your configuration. Likewise for completed todo items, they are written to done.txt.

### Configuration

topydo can be configured with one or more ini-style configuration files. topydo looks for the following configuration files in this order:

* /etc/topydo.conf
* $HOME/.topydo
* .topydo (in current working directory)
* topydo.conf (in current working directory)

Values in later configuration files override values configured higher in this list.

The following values are supported:

* Section `[topydo]`
  * `default_action`: String (default: `ls`). The default subcommand that `topydo` executes when no subcommand was given.
  * `filename`: String (default: `todo.txt`). The path of the todo.txt file to use. May be relative to the current working directory or an absolute path.
  * `archive_filename`: String (default: `done.txt`). The path where to write completed todo items to. May be relative to the current working directory or an absolute path.
  * `colors`: Boolean (default: `1`). Whether topydo should use colors in its output.
  * `highlight_projects_contexts`: Boolean (default: `1`). Whether project and context names should have a different color in the output.

* Section `[ls]`
  * `indent`: Integer (default: `0`). Print the items with an indent of the given amount of spaces.
  * `list_limit`: Integer (default: `-1`). The number of todo items that is printed by the `ls` subcommand. A negative value disables this limit.

* Section `[tags]`
  * `tag_start`: String (default: `t`). The tag to use to specify start dates.
  * `tag_due`: String (default: `due`). The tag to use to specify due dates.
  * `tag_star`: String (default: `star`). The tag to use to 'star' todo items. Starring is used to give more weight to an item when calculating an item's importance.

* Section `[sort]`
  * `sort_string`: String (default: `desc:importance,due,desc:priority`). The default sort string to use by the [[ls|ls (subcommand)]] and [[sort|sort (subcommand)]] subcommands.
  * `ignore_weekends`: Boolean (default: `1`). When calculating importance, ignore the days of the weekend.
  * `keep_sorted`: Boolean (default: `0`). Automatically sort the file after an operation, such as setting the priority or completing a todo item.