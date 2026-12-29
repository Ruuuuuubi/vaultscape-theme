# Vaultscape theme

A quiet dark and light theme for Obsidian. The parts of the window are separate cards, the icon bar is at the bottom, and the text comes first.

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

There are two ways. Use one of them:

- With the Vaultscape plugin: **Settings > Vaultscape > Theme**.
- Without it: the Style Settings plugin, under **Vaultscape theme**.

| Part | What you can change |
|---|---|
| Reading | The shade behind the text, the side panels, the boxes and the brightness of the text |
| Colours | Nine dark pages, three light pages, your own colours, and your own accent colour |
| Cards, borders and glass | Space, round corners, borders, glass, tabs, and the place and size of the icon bar |
| Text and headings | The letters, the colours of the headings, checkboxes and the width of the text |
| The window | Space in tables, the status bar and the icons of the side panels |

Under **Text and headings** there is a font that is easy to read, made for people with low vision. It is off at first.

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

Notes can use these classes in the property `cssclasses`: `wide`, `wide-page`, `no-padding`, `dashboard`, `cards`, `zen-reading`, `hide-title` and `no-title`.

A callout `[!nav]` shows its links as one quiet row.

## Privacy

The theme is one CSS file. It loads nothing from the network.

## Licence

[MIT](LICENSE)

The easy to read font is Atkinson Hyperlegible Next, with the SIL Open Font License 1.1. The font and its licence are at the end of `theme.css`. Nothing is downloaded.
