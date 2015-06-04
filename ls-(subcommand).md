Lists all relevant todo items:

Synopsis:

    ls [-x] [-s <sort_expression>] [-f <format>] [expression]

When an expression is given, only the todo items matching that expression are shown.

`-f` : Output format (default: `text`). See section _Output format_ below.

`-s` : Sort the list according to a sort expression. Defaults to the expression in the [[configuration]].

`-x` : Show all todos (i.e. do not filter on dependencies or relevance).

Relevance
---------

A todo item is considered relevant when:

* it has not been completed yet; and
* the start date (if present) has passed; and
* there are no subitems that need to be completed.

Filtering on numeric or date tags
---------------------------------

For numeric or date tags it's possible to use various comparison operators to refine the results. Moreover, for date tags it's possible to use [[relative dates]]. For example, to show only those todo items that are due today, enter:

    topydo ls due:=today

However, `=` is the default operator and you can write `topydo ls due:today` as well.

Another example is to show all overdue todo items:

    topydo ls 'due:<today'

Of course it's also possible to use absolute dates as well:

    topydo ls 'due:<=2015-12-31'

topydo understands the following operators:

* `=` - Equals (default)
* `!` - Not equals
* `<` - Less than
* `<=` - Less than or equals to
* `>` - Greater than
* `>=` - Greater than or equals to

When using a shell (which is typically the case), please note that `!`, `<` and `>` have a special meaning (history expansion and redirections). Therefore you should put the arguments between single quotes (as shown above), or escape them: `\!`, `\<` and `\>`.

Output format
-------------

`ls` supports three different output formats, using the `-f` flag:

* **text** - The default plain text format, possibly with [[colors]] and indenting.
* **ical** - Output the selected todo items as an iCalendar file (RFC 2445). This is not supported with Python 3.2.
* **json** - Output the selected todo items as a JSON file (Javascript Object Notation)