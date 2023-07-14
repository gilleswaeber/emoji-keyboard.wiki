🧪 **EXPERIMENTAL FEATURE**

The goal of plugins is to provide a way to extend the keyboard without having to recompile it.
Plugin are described in JSON files.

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
	index: Record<string, { row: number, col: number }>
}
```