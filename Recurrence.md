By adding a `rec` tag to your item, you can automatically create a new instance of it upon completion, due for the specified amount of time.

There are two modes of operation:

* Create a new instance based on the completion date (default)
* Create a new instance based on the due date (i.e. _strict_ recurrence)

The tag value's format is as follows: a number suffixed by `d`, `w`, `m` or `y` (days, weeks, months, years respectively). To enable strict recurrence, prefix the pattern with a `+`.

For example, to create a weekly recurring item:

`Water flowers due:2014-11-02 rec:1w`

Once this item is completed, a new task will be created one week from now when using the [[do|do (subcommand)]] subcommand.

An example with strict recurrence is as follows:

`Pay rent due:2015-09-01 rec:+1m`

Which creates a new instance for every first of the month.

Note that strict recurrence can also be triggered by using the `-s` flag of the [[do|do (subcommand)]] subcommand.