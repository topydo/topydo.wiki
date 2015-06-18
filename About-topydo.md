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
foundation in a solid language. Hence the rewrite in Python, sprinkled with
unit tests.

[![Flattr this git repo](http://api.flattr.com/button/flattr-badge-large.png)](https://flattr.com/submit/auto?user_id=bram85&url=https://github.com/bram85/topydo&title=topydo&language=&tags=github&category=software) 