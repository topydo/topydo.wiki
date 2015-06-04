By adding a `rec` tag to your item, you can automatically create a new instance of it upon completion, due for the specified amount of time.

The tag value's format is as follows: a number suffixed by `d`, `w`, `m` or `y` (days, weeks, months, years respectively). For example, to create a weekly recurring item:

`Water flowers due:2014-11-02 rec:1w`

Once this item is completed, a new task will be created one week from now when using the [[do|do (subcommand)]] subcommand.

By default, it will use the completion date to determine the next occurrence. Using 'strict' recurrence, the new occurrence will be based on the due date that was set for that date. Strict recurrence is used when the `-s` flag is given to the `do` subcommand.