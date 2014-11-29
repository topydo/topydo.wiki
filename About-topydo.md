topydo is a todo list application using the [todo.txt](https://github.com/ginatrapani/todo.txt-cli/wiki/The-Todo.txt-Format) format. It is inspired by the [todo.txt](https://github.com/ginatrapani/todo.txt-cli) CLI by Gina Trapani.

This todo.txt CLI is extensible, to add new subcommands or to replace existing subcommands with your own to add new functionality. A number of extensions were found in the [todo.txt-tools](https://github.com/bram85/todo.txt-tools) repository.

topydo is a rewrite of the CLI, incorporating functionality from both the original CLI and the todo.txt-tools.

### Motivation

I rewrote the CLI from scratch for multiple reasons.

First, in the long term I'd like to write the perfect todo client. The perfect
todo client is free, open source, flexible and available wherever I am.
todo.txt is the perfect format, since it's simple and plain text and not bound
to a particular tool.

Second, the current (CLI) interface is handy, but has its limits when dealing
with large swaths of todo items. The CLI and a GUI should complement each
other.

Third, the original todo.txt CLI is a huge Bash script. In my opinion it's the
wrong language to write a serious application with it. It may behave
differently on other operating systems (or sometimes it's plain broken). The
todo.txt-tools that extend the CLI were (quickly) written in Perl. It doesn't
have a proper test suite and it sometimes doesn't play very well when a user
inputs something funny.

In order to achieve the long term vision of a perfect todo list, I need a solid
foundation in a solid language. Hence the rewrite in Python, sprinkeled with
unit tests.

### Why Python 2?

You may wonder why a new project chose Python 2 over Python 3. I wrote topydo
mainly for myself, and it is supposed to be run in a corporate environment
where only Python 2 is available.

Once Python 3 becomes available in that environment, I will likely port topydo
to Python 3. It should be fairly straight-forward since topydo has no exciting
dependencies on other software.
