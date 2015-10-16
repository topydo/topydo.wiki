Lists all relevant todo items:

Synopsis:

    ls [-x] [-s <sort_expression>] [-f <format>] [expression]

When an [[expression|Filter expressions]] is given, only the todo items matching that expression are shown.

`-f` : Output format (default: `text`). See section _Output format_ below.

`-s` : Sort the list according to a sort expression. Defaults to the expression in the [[configuration]].

`-x` : Show all todos (i.e. do not filter on dependencies or relevance).

Relevance
---------

A todo item is considered relevant when:

* it has not been completed yet; and
* the start date (if present) has passed; and
* there are no subitems that need to be completed.

Output format
-------------

`ls` supports three different output formats, using the `-f` flag:

* **text** - The default plain text format, possibly with [[colors]] and indenting.
* **ical** - Output the selected todo items as an iCalendar file (RFC 2445). This is not supported with Python 3.2.
* **json** - Output the selected todo items as a JSON file (Javascript Object Notation)