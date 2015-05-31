While the todo.txt file itself only contains absolute dates, you can use relative dates when adding new todo items. The subcommands [[add|add (subcommand)]], [[ls|ls (subcommand)]] and the [[postpone|postpone (subcommand)]] understand relative dates, and will substitute those with an absolute date in YYYY-MM-DD format.

There are three categories of relative dates that topydo understands:

* A number suffixed by `d`, `w`, `m` or `y` (days, weeks, months, years respectively). For example:

  `Water flowers due:1w`

* `today` or `tomorrow`
* Week days (Monday, Tuesday, ...) including their abbreviations. This will turn into the date of the first day matching this day of the week. For example:

  `Buy groceries due:sat`

  This will add a todo item for the next Saturday (or today, if today is Saturday).

For example, to add a todo item that is to be done this Friday, you can enter this command:

`topydo add "Finish report due:fri"`

In your todo.txt file you'll see `fri` replaced by the absolute date of upcoming Friday. Note that when you'd enter such item on a Friday, then the date of Friday next week is used.

The last two categories of relative dates do not apply to specifying [[recurrence]] patterns using the `rec` tag.