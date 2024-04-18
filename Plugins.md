# How to enable plugin

You can edit `~/.config/superfile/config.toml`

example:
I want to enable metadata plugin

Please make sure you have installed the Requirements of this plugin.

After that edit `config.json` using your preferred editor:

```
$EDITOR ~/.config/superfile/config.json
```

and change:

```toml
metadata = false
```
to
```toml
metadata = true
```

# Plugins list
### Metdata
description: Show more detailed metadata

Requirements: `exiftool`

name in config.toml: `metadata`