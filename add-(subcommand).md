The `add` subcommand adds a new todo item to your list.

This subcommand does the following things:

* [[Relative dates]] for the due and start tags are automatically converted to absolute dates.

  `topydo add "(B) Feed the giraffes t:tomorrow due:5d"`

* It automatically adds the creation date to the item.
* A priority notation mid-sentence is recognized and the priority is set:

  `topydo add "Oops, forgot the priority! (A)"`

  results in an item with priority A.
* Dependencies are recorded. Use the `partof`, `before` or `after` tag, with the value of the corresponding todo item, to record the dependency. The tag is removed and replaced with the appropriate `id` or `p` tag.

  `topydo add "This item needs to be completed first! before:3"`

  So use the actual todo number, not the values in other `id` or `p` tags to refer to a particular todo item.