<p align="center">
  <img src="https://raw.githubusercontent.com/Nota-MD/Nota/main/src-tauri/icons/nota.svg" width="82" alt="Nota">
</p>

<h1 align="center">Nota Themes</h1>

<p align="center">Official interface themes and document themes for Nota.</p>

<p align="center">
  <a href="README.zh-CN.md">简体中文</a> ·
  <a href="https://github.com/Nota-MD/Nota/releases">Nota releases</a> ·
  <a href="https://nota-md.github.io/docs/">Documentation</a>
</p>

![Interface themes in Nota](docs/images/interface-themes-light.png)

Nota keeps two visual axes independent:

- **Interface themes** change menus, sidebars, controls, icons and the interface font.
- **Document themes** change the writing surface and exported document styling.

## Interface themes

| Theme | Directory | CSS id |
|---|---|---|
| Adwaita | [`ui/adwaita`](ui/adwaita/) | `adwaita` |
| GitHub | [`ui/ghub`](ui/ghub/) | `ghub` |
| Breeze / Plasma | [`ui/plasma`](ui/plasma/) | `plasma` |
| macOS | [`ui/macos`](ui/macos/) | `macos` |
| Windows 11 | [`ui/windows`](ui/windows/) | `windows` |
| Windows 10 | [`ui/windows10`](ui/windows10/) | `windows10` |
| Yaru | [`ui/yaru`](ui/yaru/) | `yaru` |
| Carbon-inspired | [`ui/carbon`](ui/carbon/) | `carbon` |
| CDE-inspired | [`ui/cde`](ui/cde/) | `cde` |
| CDE Solaris | [`ui/cde-solaris`](ui/cde-solaris/) | `cde-solaris` |

The CDE interface theme is intentionally a single classic palette. Nota's global
light/dark setting is accepted, but both values resolve to the same CDE colors.
CDE Solaris is a separate theme with the Solaris 10 Crimson palette: a slate
`#AEB2C3` body and rose `#B24D7A` frame.

Adwaita, Yaru, Breeze, GitHub, Windows 11, Windows 10, macOS, and Carbon include interface
icons from their corresponding upstream design systems where an exact semantic
match exists. Icons remain package-local under each theme's
`assets/icons-theme/` directory and retain the upstream license.

Showcase screenshots and the website preview pair each interface theme with a
compatible document theme: Adwaita/Yaru use Adwaita, GitHub uses GitHub,
Carbon uses IBM Documentation, CDE uses CDE, and the remaining interface themes
use Minimal. The application itself still keeps the two theme axes independent.

![Light interface theme gallery](docs/images/interface-themes-light.png)

![Dark interface theme gallery](docs/images/interface-themes-dark.png)

### Install an interface theme

1. Open **Settings → Appearance → Styles folder…** in Nota.
2. Copy the self-contained theme directory (`<id>/theme.css` plus assets).
3. The directory name becomes the theme id.
4. Select the theme under **Interface style**.

## Document themes

| Theme | File |
|---|---|
| Adwaita (adaptive) | [`document/adwaita/theme.css`](document/adwaita/theme.css) |
| Adwaita Light | [`document/adwaita-light/theme.css`](document/adwaita-light/theme.css) |
| Adwaita Dark | [`document/adwaita-dark/theme.css`](document/adwaita-dark/theme.css) |
| Minimal (adaptive) | [`document/minimal/theme.css`](document/minimal/theme.css) |
| Minimal Light | [`document/minimal-light/theme.css`](document/minimal-light/theme.css) |
| Minimal Dark | [`document/minimal-dark/theme.css`](document/minimal-dark/theme.css) |
| LaTeX (adaptive) | [`document/latex/theme.css`](document/latex/theme.css) |
| LaTeX Light | [`document/latex-light/theme.css`](document/latex-light/theme.css) |
| LaTeX Dark | [`document/latex-dark/theme.css`](document/latex-dark/theme.css) |
| CDE-inspired (adaptive) | [`document/cde/theme.css`](document/cde/theme.css) |
| CDE-inspired Light | [`document/cde-light/theme.css`](document/cde-light/theme.css) |
| CDE-inspired Dark | [`document/cde-dark/theme.css`](document/cde-dark/theme.css) |
| CDE Solaris (adaptive) | [`document/cde-solaris/theme.css`](document/cde-solaris/theme.css) |
| CDE Solaris Light | [`document/cde-solaris-light/theme.css`](document/cde-solaris-light/theme.css) |
| CDE Solaris Dark | [`document/cde-solaris-dark/theme.css`](document/cde-solaris-dark/theme.css) |
| Vellum (adaptive) | [`document/vellum/theme.css`](document/vellum/theme.css) |
| Vellum Light | [`document/vellum-light/theme.css`](document/vellum-light/theme.css) |
| Vellum Dark | [`document/vellum-dark/theme.css`](document/vellum-dark/theme.css) |
| GitHub (adaptive) | [`document/github/theme.css`](document/github/theme.css) |
| GitHub Light | [`document/github-light/theme.css`](document/github-light/theme.css) |
| GitHub Dark | [`document/github-dark/theme.css`](document/github-dark/theme.css) |
| IBM Documentation (adaptive) | [`document/ibm-documentation/theme.css`](document/ibm-documentation/theme.css) |
| IBM Documentation Light | [`document/ibm-documentation-light/theme.css`](document/ibm-documentation-light/theme.css) |
| IBM Documentation Dark | [`document/ibm-documentation-dark/theme.css`](document/ibm-documentation-dark/theme.css) |

![Document theme gallery](docs/images/document-themes.png)

### Install a document theme

1. Open **Settings → Document Themes → Open…**.
2. Copy the self-contained theme directory (`<id>/theme.css` plus assets).
3. Select it from the **Theme** menu.

Package rules are documented in [`docs/PACKAGE-SPEC.md`](docs/PACKAGE-SPEC.md).
The measurements and licensing boundaries used for the current system themes
are recorded in [`docs/FIGMA-ANALYSIS.md`](docs/FIGMA-ANALYSIS.md).

## Downloads and updates

Theme packages are available under [Releases](https://github.com/Nota-MD/Nota-themes/releases).

Version, compatibility and download locations are also published in
[`latest.json`](latest.json). Consumers should ignore unknown fields.

GitHub Releases use rolling date tags such as `update-20270101-1`. Theme packages
keep their own semantic versions. See [`docs/RELEASES.md`](docs/RELEASES.md):
unchanged packages in `latest.json` may continue to point at older Releases.

## Contributing

Themes must use only CSS and declared assets, work without theme-specific code in the Nota
binary, include licenses for bundled assets, preserve keyboard focus, and be tested in light
and dark modes unless the style intentionally defines a single palette.

See the [theme tutorial](https://nota-md.github.io/docs/#/developer/themes/README) for the file
format and test checklist.

## License

Theme source is BSD-2-Clause unless a directory states otherwise. Third-party fonts and icons
retain their own licenses; see [`THIRD-PARTY.md`](THIRD-PARTY.md).

## Bundled fonts

- Yaru bundles Ubuntu and Ubuntu Mono (Ubuntu Font Licence 1.0).
- Adwaita bundles Adwaita Sans and Adwaita Mono (SIL Open Font License 1.1).
- LaTeX and LaTeX Dark bundle New Computer Modern Serif/Sans/Mono (GUST Font
  License) and retain the upstream LaTeX theme's Apache-2.0 notice.
- Vellum bundles Special Elite (Apache-2.0) and Huiwen Mincho GBK (author
  statement permitting personal and commercial use).
- IBM Documentation bundles IBM Plex Sans SC and IBM Plex Mono (SIL Open Font
  License 1.1).

Each theme keeps its font licences in its own `assets/fonts/` directory. These
acknowledgements are intentionally package-local and are not copied into the
Nota About credits.
