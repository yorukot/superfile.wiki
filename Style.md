# New wiki: https://superfile.netlify.app/configure/superfile-config/

# Transparent background
You can transparent your background.
This only work when your terminal already have transparent.

> [!TIP]
> If your os is MacOs the file path should be in the `~/Library/Application Support/superfile/config.toml`

Change `~/.config/superfile/config.toml`
```toml
# ...
# change this to true
transparent_backgroun = false
#...
```

# Border style
You can change border style in the `~/.config/superfile/config.toml`

Recommended border style:

```toml
# ...
border_top = "━"
border_bottom = "━"
border_left = "┃"
border_right = "┃"
border_top_left = "┏"
border_top_right = "┓"
border_bottom_left = "┗"
border_bottom_right = "┛"
border_middle_left = "┣"
border_middle_right = "┫"
# ...
```

```toml
# ...
border_top = "─"
border_bottom = "─"
border_left = "│"
border_right = "│"
border_top_left = "╭"
border_top_right = "╮"
border_bottom_left = "╰"
border_bottom_right = "╯"
border_middle_left = "├"
border_middle_right = "┤"
# ...
```