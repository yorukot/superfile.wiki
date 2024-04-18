# How to enable plugin

You can edit `~/.config/superfile/config.toml`

example:
I want to enable metadata plugin
Please make sure you have installed the Requirements of this plugin.
After that just edit `~/.config/superfile/config.toml`

```toml
# ...
metadata = false
# ...
```
to
```toml
# ...
metadata = true
# ...
```

## Metdata
description: Show more detailed metadata

Requirements: `exiftool`

name in config.toml: `metadata`