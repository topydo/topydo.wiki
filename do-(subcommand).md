The `do` subcommand marks one or more todo items as complete.

Synopsis:

    do [--date=<DATE>] [--force] [--strict] <NUMBER1> [<NUMBER2>...]
    do [-x] -e <EXPRESSION>

It is also possible to mark todo items as complete with an [[expression|Filter expressions]] using the
-e flag. Use -x to also process todo items that are normally invisible (with
the [[ls|ls (subcommand)]] subcommand).

In case a todo has [[dependencies|dep (subcommand)]], a question is asked whether the subitems should
be marked as completed as well. When `--force` is given, no interaction is
required and the subitems are not marked completed.

In case a completed todo is [[recurring|Recurrence]], a new todo will be added to the list,
while the corresponding todo item is marked as complete. By default, the new date is calculated
based on the completion date. If the due date is in the past, today's date
is used to calculate the new recurrence date. Using `--strict` prevents this,
then the actual due date of the todo item is used to calculate the new
recurrence date. Note that a future due date is always used as such to
calculate the new due date.

Use `--date` to set a custom completion date.
