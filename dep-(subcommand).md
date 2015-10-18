The `dep` subcommand handles dependencies between tasks.

Synopsis:

    dep <add|rm> <NUMBER> [to] <NUMBER>
    dep add <NUMBER> <before|partof|after> <NUMBER>
    dep ls <NUMBER> to
    dep ls to <NUMBER>
    dep clean

* `add`: Adds a dependency between two todo items.
* `rm`: Removes a dependency between two todo items. Stale dependency tags will be cleaned up.
* `ls`: Lists all dependencies from or to a todo item.
* `clean`: Removes stale dependency tags from the todo items.

Dependencies are tracked using `id` and `p` tags, having their own number scheme. That way, they're resilient against sorting or other operations that affect the normal todo numbering scheme. A "parent" task has an `id` tag with an integer value. The child tasks have a `p` tag that has the value of the parent's `id` tag.

So in your file you'll see something like this:

    (B) Call mom id:1
    (B) Buy telephone p:1

You can add this relation with either:

    topydo dep add 1 to 2
    topydo dep add 1 after 2
    topydo dep add 2 partof 1
    topydo dep add 2 before 1

Relations to other subcommands
------------------------------

* [[do|do (subcommand)]]: When completing a parent item, the `do` subcommand will ask whether the child items should be marked as complete as well at the same time. When completing a child item, and it was the last incomplete child item of its parent, `do` will show that the parent item is active now.
* [[ls|ls (subcommand)]]: By default, `ls` hides parent todo items that have child items that have not yet been completed. Use the `-x` flag to show all todo items.