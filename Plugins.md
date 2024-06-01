# New wiki: https://superfile.netlify.app/configure/enable-plugin/

# How to enable plugin

> [!TIP]
> If your os is MacOs the file path should be in the `~/Library/Application Support/superfile/hotkeys.toml`

You can edit `~/.config/superfile/config.toml`

example:
I want to enable metadata plugin

Please make sure you have installed the Requirements of this plugin.

After that edit `config.toml` using your preferred editor:

```
$EDITOR ~/.config/superfile/config.toml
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
## Metadata
description: Show more detailed metadata

Requirements: `exiftool`

name in config.toml: `metadata`