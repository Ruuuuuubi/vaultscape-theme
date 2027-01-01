# Vaultscape theme

**Give your thoughts a place.** A quiet dark and light theme for Obsidian.

Thoughts pick things up from their surroundings. This theme keeps those surroundings calm: soft colours, clear cards, and the text first. Choose one of 14 ready themes, or make the room your own.

The parts of the window are separate cards, and the icon bar is at the bottom.

| Dark | Light |
|---|---|
| ![The dark theme with a note between two side panels](docs/dark.jpg) | ![The light theme with a note between two side panels](docs/light.jpg) |

It also fits the [Vaultscape plugin](https://github.com/Ruuuuuubi/vaultscape), which draws a moving background behind your notes. The theme works without the plugin. The cards are then solid.

| With the plugin, dark | With the plugin, light |
|---|---|
| ![The dark theme with a cabin in the snow behind a note](docs/with-plugin-dark.jpg) | ![The light theme with clouds behind a note](docs/with-plugin-light.jpg) |

## Install

From Obsidian: **Settings > Appearance > Themes > Manage**, then search for "Vaultscape". If it is not in the list yet, install it by hand.

By hand:

1. On this page, select **Code > Download ZIP**, and extract the file.
2. In Obsidian, open **Settings > Appearance**. Select the folder icon next to **Themes**. The themes folder of your vault opens.
3. Make a folder with the name `Vaultscape` there. Copy `theme.css` and `manifest.json` into it.
4. Restart Obsidian, and choose **Vaultscape** under **Settings > Appearance > Themes**.

To update the theme, replace the two files with the new ones.

## Change it

There are two ways, with the same ready themes:

- **Style Settings plugin.** Install it from **Settings > Community plugins**. Then open **Settings > Style Settings > Vaultscape theme**. Under **Start here**, choose a ready theme. Open a part below to change more: your choice there is stronger than the ready theme.
- **Vaultscape plugin.** Open **Settings > Vaultscape > Theme**. There you can also see a live picture, save your own themes and share them.

You can have both plugins. While **Change the colours of Obsidian** is on in the Vaultscape plugin, that plugin decides. Switch it off, and your choices in Style Settings come back.

| Part | What you can change |
|---|---|
| Start here | Eleven ready themes for dark mode, three for light mode, and the font that is easy to read |
| Reading | The shade behind the text, the side panels, the boxes and the brightness of the text |
| Colours | Thirteen dark pages, three light pages, your own colours, and your own accent colour |
| Cards, borders and glass | Space, round corners, borders, glass, tabs, and the place and size of the icon bar |
| Text and headings | The letters, the colours of the headings, checkboxes and the width of the text |
| The window | Space in tables, the status bar and the icons of the side panels |

Under **Buttons and small helpers** there are more switches. All of them are on at first, and you can switch off each one:

- **Tabs above the cards.** Off: the tabs stand inside the card.
- **Side panel buttons at the bottom.** In the two lower corners.
- **One title in a note.** Hides the file name when the note starts with its own heading 1.
- **Less space above the title.** On a computer.
- **Small properties.** More of them fit, also in the side panel.
- **Less space beside file lists.** For the file list and the Notebook Navigator plugin.
- **Hide the buttons of the graph.** They show when the mouse is there.
- **Show sizes while you change them.** The width of a side panel, the height of a pane and the text size.
- **Small calendar.** For the Calendar plugin.
- **Side panel as wide as the phone.**

## In a note

Add the property `cssclasses` to a note, and write one or more of these names in it:

| Name | What it does |
|---|---|
| `wide-page` | The note uses the full width of the pane, with a small gap at each side. Good for dashboards and wide tables |
| `no-padding` | Almost no gap at the sides. Good for a list of tasks, or a note in a side panel |
| `no-title` | Hides the title, the properties and the empty space above |
| `hide-title` | Hides only the title |
| `wide`, `dashboard` | The full width with a larger gap. `dashboard` also has smaller headings |
| `cards` | Shows a table as cards |
| `zen-reading` | A calm, narrow page |

Example, at the top of the note:

```yaml
---
cssclasses:
  - wide-page
---
```

The gap of `wide-page` is 10 px. To change it for all notes, use **Settings > Vaultscape > Theme > Cards and icons > Side gap**, or **Side gap of wide pages** in the Style Settings plugin.

A callout `[!nav]` shows its links as one quiet row.

## Privacy

The theme is one CSS file. It loads nothing from the network.

## Help

[Report a fault or suggest a change](https://github.com/Ruuuuuubi/vaultscape-theme/issues/new). To help with the theme, read [CONTRIBUTING.md](CONTRIBUTING.md).

## Licence

[MIT](LICENSE)

The easy to read font is Atkinson Hyperlegible Next, with the SIL Open Font License 1.1. The font and its licence are at the end of `theme.css`. Nothing is downloaded.
