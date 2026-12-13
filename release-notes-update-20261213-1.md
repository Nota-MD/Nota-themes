# update-20261213-1

Rolling update for the Nota interface and document theme packages.

## UI themes 0.9.0

- Adds the Carbon interface theme.
- Adds the CDE Solaris interface theme.
- Keeps native Adwaita, macOS, Windows and existing theme assets
  package-local.

## Document themes 0.9.0

- Adds the complete light, dark and adaptive document theme sets.
- Adds the IBM Documentation light, dark and adaptive variants.
- Improves IBM code-block line-number contrast while keeping source-mode
  gutters legible on the document surface.
- Adds the Carbon and CDE Solaris document theme families.

## Compatibility

Theme package identities and import layout are unchanged. Existing theme
selections keep working; the rolling `latest.json` advances both package
pointers to this update.
