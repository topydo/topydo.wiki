Several commands, such as [[ls|ls (subcommand)]], may operate on filter expressions to only select those todo items matching an expression. These commands are:

* `ls`
* `del`
* `depri`
* `do`
* `edit`
* `postpone`
* `pri`

Syntax
------

* A filter expression consists of several terms separated by whitespace.
* A todo item must match _every_ term in order to be selected/shown.
* A term is evaluated case insensitively, unless a term contains at least one capital. This does not affect the case evaluation of other terms in the expression.
* A term can be negated by starting it with a minus sign `-`. See the note below about negation.

Negation and flags
------------------

Most commands accept additional flags to tune their behavior, such as `topydo ls -x`. These flags, like negated terms, also start with a minus sign `-`. Suppose you want to show all items without the letter a:

    topydo ls -a

This is confusing, since `-a` does not exist and `ls` will barf at you for passing an invalid flag. The getopt convention is used here to separate flags from positional arguments, using `--`:

    topydo ls -- -a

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

When using a shell (which is typically the case), please note that `!`, `<` and `>` have a special meaning (history expansion and redirections). Therefore you should put the arguments between single quotes (as shown above), or escape them: `\!`, `\<` and `\>`. Escaping/quoting is not required in [[prompt|Prompt-mode]] mode.

Filtering on priority (not yet released - in master branch since Sep 30 2015)
---------------------

It's possible to refine results based on priorities in similiar way as with numeric and date tags. All operators listed above are supported. For example to show all todo items with priority "A" enter:

    topydo ls '(=A)'
	
or just
	
    topydo ls '(A)'

Very convenient option is also to show all todo items without priority:

    topydo ls '(<Z)'
	
Please note that parentheses have special meaning in the shell so you should put the arguments between single quotes or escape them: `\(`, `\)` in the same manner as with operators listed above, unless you're using topydo in [[prompt|Prompt-mode]] mode.


Examples
--------

Show all todo items of the HomeImprovement project:

    topydo ls +HomeImprovement

Show all todo items except items of the HomeImprovement project:

    topydo ls -- -+HomeImprovement

Show all overdue todo items:

    topydo ls due:<today

Show all todo items with priority greater than **D** *(not yet released)*:

    topydo ls (>D)
    
Give priority **C** to all unprioritized todo items *(not yet released)*:

    topydo pri -e (<Z) C
    
Complete all todo items that are due today:

    topydo do -e due:today

Edit all todo items without a due date:

    topydo edit -x -e -due: