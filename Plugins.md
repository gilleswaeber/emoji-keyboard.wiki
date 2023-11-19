🧪 **EXPERIMENTAL FEATURE**

The goal of plugins is to provide a way to extend the keyboard without having to recompile it.
Plugin are described in JSON files.

Existing plugins:
- [Factorio Plugin](https://github.com/gilleswaeber/emoji-keyboard-factorio/releases/download/v1.0.0/factorio-plugin-1.1.87-en.zip) ([Emoji Keyboard Export](https://mods.factorio.com/mod/emoji-keyboard-export) mod for [Factorio](https://www.factorio.com/))
- [Ninja Cat](https://github.com/gilleswaeber/emoji-keyboard/releases/download/v1.6/ninja-cat-plugin.zip) the 6 ninja cat emojis from the Windows 10 insider program

Currently the features allow to:
- add new boards
- declare sprite maps

Current limitations:
- added symbols are not searchable
- aliases cannot be added

Specification for plugin files (🧪 subject to change any time):
```typescript
type PluginData = {
	name: string;
	symbol: KeyCap;
	boards?: EmojiKeyboard[];
	spriteMaps?: Record<string, SpriteMap>;
}

type SpriteMap = {
	path: string,
	width: number,
	height: number,
	cols: number;
	rows: number;
	padding?: number;
	index: Record<string, { row: number, col: number }>
}
```