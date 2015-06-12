A sort expression specifies how the todo items should be sorted. It is used by the subcommands [[sort|sort (subcommand)]] and [[ls|ls (subcommand)]]. It can also be written in the [[configuration]] with `sort_expression`.

The expression is a comma separated list of attributes to sort on. The list is evaluated in order, which means that the first attribute takes higher precedence, then the second, etc.

The following attributes are supported:

* `priority` - Sort by priority.
* `creation` - Sort by creation date.
* `completed` - Sort by completion date.
* `importance` - Sort by [[importance]].
* `importance-avg` - Sort by importance, also taking the importance of parent items into account when there are [[dependencies|dep (subcommand)]].
* `text` - Sort by text
* *tag* - Sort by tag value of the given tag. Todo items without such tag obtain the lowest sort order. A common usage is to specify `due` to sort by due date.

Each attribute can optionally be prefixed with `asc:` and `desc:` to specify ascending or descending sort respectively. If not specified, ascending sort is assumed.

### Example

This is the default sort expression in topydo:

    desc:importance,due,desc:priority

Written out in full it means:

* Descending sort by [[importance]];
* Then ascending sort by due date (note that `due` refers to a tag name used for due dates)
* Finally, a descending sort by priority.