# Noctalia + Umbriel

| Arquivo | Destino |
|---|---|
| `noctalia-config.toml` | `~/.local/state/noctalia/settings.toml` |
| `config.toml` | `~/.config/umbriel/config.toml` |

## Restaurar

```bash
mkdir -p ~/.local/state/noctalia ~/.config/umbriel
cp noctalia-config.toml ~/.local/state/noctalia/settings.toml
cp config.toml ~/.config/umbriel/config.toml
```

Ou por symlink:

```bash
ln -sf "$PWD/noctalia-config.toml" ~/.local/state/noctalia/settings.toml
ln -sf "$PWD/config.toml" ~/.config/umbriel/config.toml
```

Ajuste `[output.*]` ao monitor do destino.
