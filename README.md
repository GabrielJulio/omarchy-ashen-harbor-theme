# Ashen Harbor

## Codex terminal colors

From this repository, copy the theme into Codex’s themes directory.

```bash
install -Dm644 ashen-harbor.tmTheme "${CODEX_HOME:-$HOME/.codex}/themes/ashen-harbor.tmTheme"
```

In Codex, open `/theme` and select `ashen-harbor`. Shell command names use the red from `colors.toml`.

## Unknown commands in Zsh

If you use `zsh-syntax-highlighting`, add this line to your Zsh config after the plugin loads. It gives unrecognized command names a muted blue highlight while you type.

```zsh
ZSH_HIGHLIGHT_STYLES[unknown-token]='fg=#8796a2,bold'
```
