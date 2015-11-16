topydo can be configured with one or more ini-style configuration files. topydo looks for the following configuration files in this order:

* /etc/topydo.conf
* $HOME/.topydo
* .topydo (in current working directory)
* topydo.conf (in current working directory)
* topydo.ini (in current working directory) (for improved Windows support)
* A configuration file passed with the `-c` flag

Values in later configuration files override values configured higher in this list.

The following values are supported under their corresponding section names:

### `[topydo]`
  * `default_command`: String (default: `ls`). The default subcommand that `topydo` executes when no subcommand was given.
  * `filename`: String (default: `todo.txt`). The path of the todo.txt file to use. May be relative to the current working directory or an absolute path.
  * `archive_filename`: String (default: `done.txt`). The path where to write completed todo items to. May be relative to the current working directory or an absolute path.
  * `colors`: Boolean (default: `1`). Whether topydo should use colors in its output. Having this enabled may cause corrupted output on Windows systems ([issue #32](https://github.com/bram85/topydo/issues/32)).
  * `identifiers`: String (default: `linenumber`). How todo items are identified, using line numbers (`linenumber`) or alphanumeric codes (`text`). See [[How to use]] for more info.
  * `backup_count`:  Integer (default: `5`). Number of backups stored in backup file. 0 disables backup functionality.

### `[add]`
  * `auto_creation_date`: String (default: `1`). Automatically add the creation date to new items.

### `[ls]`
  * `hide_tags`: String (default: `id,p,ical`). Hide these tags and their values from the `ls` output.
  * `indent`: Integer (default: `0`). Print the items with an indent of the given amount of spaces.
  * `list_limit`: Integer (default: `-1`). The number of todo items that is printed by the `ls` subcommand. A negative value disables this limit.
  * `list_format`: String (default: `|%I| %x %{(}p{)} %c %s %k %{due:}d %{t:}t`). A [[format string|Format strings]] to customize the output of `ls`

### `[tags]`
  * `tag_start`: String (default: `t`). The tag to use to specify start dates.
  * `tag_due`: String (default: `due`). The tag to use to specify due dates.
  * `tag_star`: String (default: `star`). The tag to use to 'star' todo items. Starring is used to give more weight to an item when calculating an item's importance.

### `[sort]`
  * `sort_string`: String (default: `desc:importance,due,desc:priority`). The default [[sort expression|sort expressions]] to use by the [[ls|ls (subcommand)]] and [[sort|sort (subcommand)]] subcommands.
  * `ignore_weekends`: Boolean (default: `1`). When calculating [[importance]], ignore the days of the weekend.
  * `keep_sorted`: Boolean (default: `0`). Automatically sort the file after an operation, such as setting the priority or completing a todo item.

### `dep`
  * `append_parent_projects`: Boolean (default: `0`). When adding a new child todo item (a dependency of another todo item), automatically append the project names of the parent item to the child.
  * `append_parent_contexts`: Boolean (default: `0`). Similar to the option above, except for contexts.

### `[colorscheme]`

  See for more information the [[Colors]] page for more information about colors.

  * `priority_colors`: String (default: `A:cyan,B:yellow,C:blue`). A comma-separated list of `priority:color` combinations, specifying a color for each priority.
  * `project_color`: String / Integer (default: `red`). Specifies the color of projects.
  * `context_color`: String / Integer (default: `magenta`). Specifies the color of contexts.
  * `metadata_color`: String / Integer (default: `green`). Specifies the color of tags and their values.
  * `link_color`: String / Integer (default: `cyan`). Specifies the color of URLs appearing in todo items (does not affect URLs appearing as tag values).

### `[aliases]`
Aliases are like aliases in a shell (bash, zsh, ...): it's a shortcut for frequently used commands/flags.

```ini
[aliases]
lsx = ls -x
```