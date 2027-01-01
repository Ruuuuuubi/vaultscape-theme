# Help with the Vaultscape theme

Thank you for your interest. Each report and each idea helps.

## Report a fault

[Open an issue](https://github.com/Ruuuuuubi/vaultscape-theme/issues/new). Write what you did, what you saw, and what you expected. Add your version of Obsidian, the device and a picture. Do not show private notes in the picture.

## Suggest a change in the code

1. Open an issue first, so that we agree on the change before you do the work.
2. Change `theme.css`. Test it in dark and in light mode, with and without the Vaultscape plugin.
3. Send a pull request with one change. Say how you tested it.

## Rules of this project

- The theme loads nothing from the network. Fonts and pictures are in the file.
- Use the CSS variables of Obsidian where they exist, and short selectors.
- Do not use `!important`: a reader must be able to change each rule with a CSS snippet.
- Each option is in the settings block at the top of `theme.css`, for the Style Settings plugin.
- Your work must fit the [MIT licence](LICENSE).
