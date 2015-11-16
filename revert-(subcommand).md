Reverts the last command.

Synopsis:

    revert

topydo searches for proper backup in backup file relative to todo.txt file (typically _.todo.bak_ in the same directory as _todo.txt_). It won't do anything if no backups were saved or it couldn't find backup corresponding to current state of todo.txt file.

The number of revisions can be configured with the `backup_count` configuration option:

```ini
[topydo]
backup_count = 5
```