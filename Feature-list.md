topydo contains a number of features that are lacking in the original [todo.txt](https://github.com/ginatrapani/todo.txt-cli/wiki/The-Todo.txt-Format) specification, such as:

* Support for **start** and **due dates**;
* Custom and fine-grained **[[sorting|sort (subcommand)]]**;
* **Dependencies** between todo items (see [[dep|dep (subcommand)]]);
* Have **[[recurring|Recurrence]]** tasks;
* Easily **[[postpone|postpone (subcommand)]]** todo items;
* Add, modify and remove **[[tags|tag (subcommand)]]** in todo items;
* Identify a todo item not only by its number, but also by a **regular expression**;
* Usage of **[[relative dates]]** when adding or listing todo items;
* [[Backup|backup]] your todo.txt and archive after each modification and [[revert|revert (subcommand)]] if necessary (*in master branch, but not yet released*);

Your todo.txt file is still **compatible** with other todo.txt tools, and is **self-contained**; all information to make these features work is stored along with the todo items themselves by using tags.