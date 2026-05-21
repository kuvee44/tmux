# Tmux Configuration

A clean tmux setup with a `Ctrl-a` prefix, mouse support, vi-style copy mode,
Tokyo Night theme, smooth scrolling, datetime/weather/battery status modules,
and TPM plugin management.

## Preview

This configuration uses:

- Prefix: `Ctrl-a`
- Theme: Tokyo Night, `moon` variant
- Mouse support: enabled
- Copy mode: vi-style keys
- Status bar: datetime, weather, and battery modules
- Better mouse scrolling via `tmux-better-mouse-mode`

## Requirements

Install tmux first.

### Ubuntu / Debian

```bash
sudo apt update
sudo apt install tmux git jq
```

### macOS

```bash
brew install tmux git jq
```

For the best visual result, use a Nerd Font in your terminal, because the theme
uses icon glyphs.

## Installation

Clone this repository:

```bash
git clone https://github.com/kuvee44/tmux.git ~/tmux-config
```

Install TPM, the Tmux Plugin Manager:

```bash
git clone https://github.com/tmux-plugins/tpm ~/.tmux/plugins/tpm
```

Link the config file:

```bash
ln -sf ~/tmux-config/.tmux.conf ~/.tmux.conf
```

Start tmux:

```bash
tmux
```

Install plugins with TPM:

```text
Ctrl-a I
```

The `I` is uppercase.

## Reloading the config

Inside tmux, reload the config with:

```text
Ctrl-a r
```

Or run:

```bash
tmux source-file ~/.tmux.conf
```

## Key bindings

### Prefix

```text
Ctrl-a
```

The default `Ctrl-b` prefix is disabled.

### Panes

| Key | Action |
| --- | --- |
| `Ctrl-a -` | Split pane vertically |
| <kbd>Ctrl-a</kbd> <kbd>\\</kbd> | Split pane horizontally |
| `Ctrl-a z` | Toggle pane zoom |
| `Alt + Left` | Move to pane on the left |
| `Alt + Right` | Move to pane on the right |
| `Alt + Up` | Move to pane above |
| `Alt + Down` | Move to pane below |
| `Ctrl-a Ctrl-Left` | Resize pane left |
| `Ctrl-a Ctrl-Right` | Resize pane right |
| `Ctrl-a Ctrl-Up` | Resize pane up |
| `Ctrl-a Ctrl-Down` | Resize pane down |

### Windows

| Key | Action |
| --- | --- |
| `Ctrl-a c` | Create a new window in the current path |
| `Ctrl-a ,` | Rename current window |
| `Ctrl-a &` | Kill current window |

### Copy mode

| Key | Action |
| --- | --- |
| `Ctrl-a [` | Enter copy mode |
| `Ctrl-a ]` | Paste buffer |

Copy mode uses vi-style keys.

## Theme configuration

The config uses:

```tmux
set -g @plugin 'fabioluciano/tmux-tokyo-night'
set -g @theme_variation 'moon'
```

Weather is configured for:

```tmux
set -g @theme_plugin_weather_location 'Ho Chi Minh City, Vietnam'
```

You can change this value in `.tmux.conf` to your own city.

## Plugins

This config uses TPM to install and manage plugins.

Main plugins:

- `tmux-plugins/tpm`
- `fabioluciano/tmux-tokyo-night`
- `nhdaly/tmux-better-mouse-mode`

After editing plugin entries in `.tmux.conf`, reload tmux and press:

```text
Ctrl-a I
```

To remove plugins that are no longer listed:

```text
Ctrl-a Alt-u
```

## Troubleshooting

### Icons look broken

Install and select a Nerd Font in your terminal.

Examples:

- JetBrainsMono Nerd Font
- FiraCode Nerd Font
- Hack Nerd Font

### Weather does not show

Make sure `jq` is installed:

```bash
jq --version
```

If not installed:

```bash
sudo apt install jq
```

On macOS:

```bash
brew install jq
```

### Plugins are not installed

Make sure TPM exists:

```bash
ls ~/.tmux/plugins/tpm
```

If it does not exist, install it:

```bash
git clone https://github.com/tmux-plugins/tpm ~/.tmux/plugins/tpm
```

Then open tmux and press:

```text
Ctrl-a I
```

## Updating

Pull the latest version:

```bash
cd ~/tmux-config
git pull
```

Reload tmux:

```bash
tmux source-file ~/.tmux.conf
```

Then update plugins:

```text
Ctrl-a U
```
