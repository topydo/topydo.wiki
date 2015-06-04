**WARNING:** Deprecated subcommand, please use `ls -f ical` instead.

Prints the todo list as an iCalendar file.

Synopsis:

    ical [-x] [expression]

Similar to [[ls|ls (subcommand)]], except that the todos are printed in iCalendar
format (RFC 2445) that can be imported by other calendar applications.

By default prints the active todo items, possibly filtered by the given
expression.

While specifying the sort order is supported (`-s` flag), like in `ls`, this is
not meaningful in the context of an iCalendar file.

**Note 1**: be aware that this is not necessarily a read-only operation. This
subcommand may add ical tags to the printed todo items containing a unique ID.
Completed todo items may be archived.

**Note 2**: topydo does not support reading iCalendar files, this is merely a dump.
Changes made with other iCalendar enabled applications will not be processed.
Suggested usage is to use the output as a read-only calendar.

**Note 3**: The `ical` subcommand only works for Python 2.7 and 3.3+.