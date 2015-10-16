The `edit` subcommand launches a text editor to edit todos.

Synopsis:

    edit
    edit <NUMBER1> [<NUMBER2> ...]
    edit -e [-x] [expression]
    edit -d


Without any arguments it will just open the todo.txt file. Alternatively it can
edit todo item(s) with the given number(s) or edit [[relevant todos|ls (subcommand)#relevance]] matching
the given [[expression|Filter expressions]]. It is also possible to open the archive file.

By default it will use $EDITOR in your environment, otherwise it will fall back
to 'vi'.

`-e` : Treat the subsequent arguments as an [[expression|Filter expressions]].  
`-x` : Edit *all* todos matching the expression (i.e. do not filter on
     dependencies or relevance).  
`-d` : Open the archive file.  