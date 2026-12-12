# VS Code

My VS Code settings, keybindings, snippets and extension list for Linux.

## Setup

With VS Code closed, clone into an unused directory and set
`VSCODE_PORTABLE` in your shell profile.

```sh
export VSCODE_PORTABLE="${XDG_CONFIG_HOME:-$HOME/.config}/vscode"
git clone https://github.com/siuyutpang/vscode.git "$VSCODE_PORTABLE"
```

Install the extensions with the VS Code CLI.

```sh
xargs -n 1 code --install-extension < "$VSCODE_PORTABLE/extensions.txt"
```

The settings reference Zsh, Fcitx 5, Iosevka and LXGW WenKai Mono.
