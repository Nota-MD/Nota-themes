# Adwaita (read-only built-in document theme)

This directory is part of the Nota installation content. **Do not create, modify, or delete any files here**.
`theme.css` and `dark.css` are read-only built-in themes shipped with the application; files with the same names in the user directory
will not override them either.

## Where to put custom document themes

Document themes only control the body text of the editing area and are not the same as UI styles. UI styles have a separate `ui-styles`
directory.

### Linux / other XDG Unix-like systems

Default directory:

```text
~/.config/nota/themes/
```

When `XDG_CONFIG_HOME` is set:

```text
$XDG_CONFIG_HOME/nota/themes/
```

### macOS

```text
~/Library/Application Support/nota/themes/
```

### Windows

```text
%APPDATA%\nota\themes\
```

Usually expands to:

```text
C:\Users\<username>\AppData\Roaming\nota\themes\
```

## User theme format

User theme ids use ASCII letters, digits, `-`, and `_`. For example:

```text
my-theme.css
```

In CSS, you can use relative paths to reference resources in the same directory or in the theme root directory:

```css
@font-face {
  font-family: "My Theme";
  src: url("./assets/fonts/theme.ttf");
}

:root {
  --doc-bg: #ffffff;
  --doc-fg: #222222;
  --font-doc: "My Theme", serif;
}
```

On Unix-like systems, paths use `/`; in Windows CSS URLs, use `/` or correctly escaped relative URLs;
do not hard-code machine-local absolute paths such as `C:\...`. For third-party resources such as fonts, the license must be placed next to the resource.

`adwaita` and `adwaita-dark` are reserved ids and cannot be overridden by user themes.
UI styles are not document themes; do not put them in `themes/`; UI styles use the separate
`ui-styles/` directory.
