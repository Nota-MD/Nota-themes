# IBM Documentation Dark

A Nota documentation theme for the dark version of IBM Documentation. It follows the technical documentation character and Carbon neutral color system of IBM Documentation, and consistently uses Carbon dark tokens, without depending on whether the operating system has dark mode enabled.

- IBM Plex Sans SC offline Chinese body text
- IBM Plex Mono offline code font
- IBM Plex Math offline formula font
- IBM Carbon blue links and interactive accent colors
- Clear heading hierarchy and thin borders
- Light gray code blocks, table headers, and auxiliary areas
- Blue left quotation line
- Carbon dark paper, code block, table, and quotation color scheme
- Does not include the IBM logo, site navigation, feedback controls, or other site-level UI

## Installation

Open Nota's **Settings → Document Themes → Open…**, select `theme.css` in this directory, or copy the entire `ibm-documentation-dark` directory to the document themes directory and then select it from the theme menu.

The theme directory must remain complete, because `theme.css` loads offline fonts from `assets/fonts/`.

## Fonts

This theme includes the following IBM Plex font files:

- IBM Plex Sans SC Regular, SemiBold, Bold
- IBM Plex Mono Regular
- IBM Plex Math Regular

The fonts come from IBM's official `IBM/plex` project, corresponding to the npm packages `@ibm/plex-sans-sc@1.1.0`, `@ibm/plex-mono@2.5.0`, and `@ibm/plex-math@1.1.0`. The fonts are distributed under the SIL Open Font License 1.1, and the license text is located in `assets/fonts/`.

`assets/fonts/SHA256SUMS` is used to verify the integrity of the font files.

## Theme Scope

This theme only controls Nota's document paper and export layout, and does not change Nota's sidebar, tabs, menus, buttons, or other application interface.
