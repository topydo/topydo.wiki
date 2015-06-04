With topydo >= 0.4 you can define your own color scheme for the output of the [[ls|ls (subcommand)]] subcommand. This is done in the [[configuration]] file as follows:

```ini
[colorscheme]
priority_colors = A:cyan,B:yellow,C:blue
project_colors = red
context_colors = magenta
metadata_colors = green
link_colors = cyan
```

A color can be specified in two ways:

* **String** As a string, as shown in the example above. The following colors are supported:

  black, red, green, yellow, blue, magenta, cyan, gray, darkgray, light-red, light-green, light-yellow, light-blue, light-magenta, light-cyan, white

  They all correspond to ANSI colors that are supported by about any console.

* **Integer** If your console supports 256 colors, you can also enter an integer that corresponds to the color on the [[xterm 256 color chart|http://en.wikipedia.org/wiki/File:Xterm_256color_chart.svg]].

  ```ini
  [colorscheme]
  project_color = 166
  ```

You can also leave the color empty, that particular item will be colored according to its surrounding text (usually determined by the item's priority). If you leave `priority_colors` empty, todo items will have a neutral color.

```ini
[colorscheme]
; Do not highlight projects and contexts
project_color =
context_color =