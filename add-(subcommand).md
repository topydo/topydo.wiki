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

## Importing todo items

With the `-f` flag you can import todo items into your main todo.txt file:

```
> cat import.txt
Water the flowers due:fri (C)
> topydo add -f import.txt
> cat todo.txt
(C) 2015-05-31 This item was already in todo.txt
(C) 2015-06-02 Water the flowers due:2015-06-05
```

As you can see, you can enter the items exactly in your imported todo file as you normally would do with `topydo add`. When importing, all tags, priorities and creation dates will be properly set.

You can also use `-` as a filename which will read the items line by line from the standard input. Doing so, you can enter multiple items at once:

```
> topydo add -f - <<END
Water the flowers due:fri (C)
Book tickets for concert due:tomorrow (B)
END
```