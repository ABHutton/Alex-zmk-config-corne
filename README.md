This is my Corne V3 zmk config.

## Keymap

Source: [`config/corne.keymap`](config/corne.keymap). Three layers: Default, Lower and Raise.

- **Super\*** (Cmd on macOS) and **Alt\*** are one-shot (sticky): tap one and it applies to the next key only, e.g. tap Super, then C → `Cmd+C`. Hold it for a normal modifier. It stays active for 1.5 s, so other modifiers and layer keys can join in: tap Alt, hold Shift, hold Lower, tap 1 → `Alt+Shift+1`.
- **Lower** and **Raise** are momentary: the layer is active only while the key is held.
- **▼** marks the key you're holding to reach that layer.

### Default

```
╭───────┬───────┬───────┬───────┬───────┬───────╮   ╭───────┬───────┬───────┬───────┬───────┬───────╮
│  Esc  │   Q   │   W   │   E   │   R   │   T   │   │   Y   │   U   │   I   │   O   │   P   │  Bksp │
├───────┼───────┼───────┼───────┼───────┼───────┤   ├───────┼───────┼───────┼───────┼───────┼───────┤
│  Tab  │   A   │   S   │   D   │   F   │   G   │   │   H   │   J   │   K   │   L   │   ;   │   '   │
├───────┼───────┼───────┼───────┼───────┼───────┤   ├───────┼───────┼───────┼───────┼───────┼───────┤
│  Ctrl │   Z   │   X   │   C   │   V   │   B   │   │   N   │   M   │   ,   │   .   │   /   │  Alt* │
╰───────┴───────┴───────┬───────┼───────┼───────┤   ├───────┼───────┼───────┬───────┴───────┴───────╯
                        │ Super*│ Space │ Lower │   │ Raise │ Enter │ Shift │
                        ╰───────┴───────┴───────╯   ╰───────┴───────┴───────╯
```

### Lower (hold Lower)

```
╭───────┬───────┬───────┬───────┬───────┬───────╮   ╭───────┬───────┬───────┬───────┬───────┬───────╮
│  Esc  │   !   │   @   │   #   │   $   │   %   │   │   ^   │   &   │   *   │   (   │   )   │  Bksp │
├───────┼───────┼───────┼───────┼───────┼───────┤   ├───────┼───────┼───────┼───────┼───────┼───────┤
│  Tab  │   1   │   2   │   3   │   4   │   5   │   │   6   │   7   │   8   │   9   │   ;   │   '   │
├───────┼───────┼───────┼───────┼───────┼───────┤   ├───────┼───────┼───────┼───────┼───────┼───────┤
│  Ctrl │   -   │   =   │   \   │   [   │   ]   │   │   `   │   0   │   ,   │   .   │   /   │  Alt* │
╰───────┴───────┴───────┬───────┼───────┼───────┤   ├───────┼───────┼───────┬───────┴───────┴───────╯
                        │ Super*│ Space │   ▼   │   │       │ Enter │ Shift │
                        ╰───────┴───────┴───────╯   ╰───────┴───────┴───────╯
```

### Raise (hold Raise)

```
╭───────┬───────┬───────┬───────┬───────┬───────╮   ╭───────┬───────┬───────┬───────┬───────┬───────╮
│  Esc  │ BT Clr│  Play │  Mute │  End  │  Vol+ │   │  PgUp │   {   │   }   │   [   │   ]   │  Bksp │
├───────┼───────┼───────┼───────┼───────┼───────┤   ├───────┼───────┼───────┼───────┼───────┼───────┤
│  Tab  │   +   │   -   │   ~   │   _   │  Del  │   │   ←   │   ↓   │   ↑   │   →   │   ;   │   '   │
├───────┼───────┼───────┼───────┼───────┼───────┤   ├───────┼───────┼───────┼───────┼───────┼───────┤
│  Ctrl │ BT Nxt│  C-b  │   |   │  Shot │  Vol- │   │  PgDn │  Home │   ,   │   .   │   /   │  Alt* │
╰───────┴───────┴───────┬───────┼───────┼───────┤   ├───────┼───────┼───────┬───────┴───────┴───────╯
                        │ Super*│ Space │       │   │   ▼   │ Enter │ Shift │
                        ╰───────┴───────┴───────╯   ╰───────┴───────┴───────╯
```

| Key | Action |
| --- | --- |
| BT Clr | Clear the current Bluetooth profile's pairing |
| BT Nxt | Switch to the next Bluetooth profile |
| Play | Media play/pause |
| Mute / Vol+ / Vol- | Media mute, volume up, volume down |
| C-b | `Ctrl+B` (tmux prefix) |
| Shot | `Cmd+Shift+4` (macOS region screenshot) |

## macOS + AeroSpace

Each modifier has one job:

| Modifier | Key | Job |
| --- | --- | --- |
| Cmd | Super\* (left thumb) | App shortcuts: copy/paste, close, tabs, `Cmd+Space` launcher |
| Alt | Alt\* (right pinky) | AeroSpace window management |
| Ctrl | Ctrl (left pinky) | Terminal and Neovim |

AeroSpace bindings (`~/.aerospace.toml`), with the Omarchy key they replace:

| Keys | Action | Omarchy |
| --- | --- | --- |
| `Alt+1…9`, `Alt+0` | Go to workspace 1-10 | `Super+1…0` |
| `Alt+Shift+1…0` | Move window to workspace (and follow it) | `Super+Shift+1…0` |
| `Alt+H/J/K/L` | Focus left/down/up/right | `Super+arrows` |
| `Alt+Shift+H/J/K/L` | Move window | `Super+Shift+arrows` |
| `Alt+-` / `Alt+=` | Shrink / grow | `Super+-` / `Super+=` |
| `Alt+F` | Fullscreen | `Super+F` |
| `Alt+T` | Toggle floating | `Super+T` |
| `Alt+/` | Toggle split direction | `Super+J` |
| `Alt+,` | Accordion layout | none |
| `Alt+Tab` | Previous workspace | `Super+Ctrl+Tab` |
| `Alt+Shift+Tab` | Move workspace to next monitor | `Super+Shift+Alt+arrows` |
| `Alt+Enter` | New Rex window | `Super+Return` |
| `Alt+Shift+B` | Zen browser | `Super+Shift+B` |
| `Alt+Shift+;` | Service mode (reset layout, float, reload) | none |

`Alt+arrows` is left unbound on purpose: `Option+←/→` is word-jump in macOS text fields.
