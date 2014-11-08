By adding a `rec` tag to your task, you can automatically create a new instance of it, due for the specified amount of time.

The format is as follows: a number suffixed by `d`, `w`, `m` or `y` (days, weeks, months, years respectively). For example, to create a weekly recurring task:

`Water flowers due:2014-11-02 rec:1w`

Once this task is completed, a new task will be created one week from now when using the [[do|do (subcommand)]] subcommand.

By default, it will use the completion date to determine the next occurrence. Using 'strict' recurrence, the new occurrence will be based on the due date that was set for that date. Strict recurrence is used when the `-s` flag is given to the do subcommand.