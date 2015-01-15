Lists all relevant todo items:

Synopsis:

    ls [-x] [-s <sort_expression>] [expression]

When an expression is given, only the todo items matching that expression are shown.

`-s` : Sort the list according to a sort expression. Defaults to the expression in the [[configuration]].

`-x` : Show all todos (i.e. do not filter on dependencies or relevance).

Relevance
---------

A todo item is considered relevant when:

* it has not been completed yet; and
* the start date (if present) has passed; and
* there are no subitems that need to be completed.