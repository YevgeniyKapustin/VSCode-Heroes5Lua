# Heroes5Lua

<img src="images/language_icon.png" align="right" width="64" alt="" />

VS Code support for the Lua scripts of *Heroes of Might and Magic V*: map
scripts, triggers and mods.

## What it does

- **Completion** for about 200 script functions and 640 game constants
  (creatures, spells, artifacts, buildings, objects).
- **Hover docs**: signature, parameters, return value and an example for each
  function; the value and meaning of each constant.
- **Highlighting**: Lua keywords, strings, numbers, comments and game API
  calls.
- Its own icon for `.lua` and `.h5lua` files.

## Install

The extension is not in the Marketplace yet. Build it from source:

```bash
git clone https://github.com/YevgeniyKapustin/VSCode-Heroes5Lua.git
cd VSCode-Heroes5Lua
npx @vscode/vsce package
code --install-extension heroes5lua-0.0.1.vsix
```

Or open the folder in VS Code and press `F5` to try it in a new window.

## Settings

| Setting | Values | What it changes |
| --- | --- | --- |
| `heroes5lua.language` | `en` (default), `ru` | Language of completion and hover docs |

The Russian docs are not translated yet: `ru` shows the English text.

## Limits

- The extension takes over every `.lua` file, not only Heroes V scripts.
- Highlighting knows only part of Lua: `local`, `then`, `else`, `and`, `or`
  and single-quoted strings are not coloured yet.

## License

[CC BY-NC 4.0](LICENSE).
